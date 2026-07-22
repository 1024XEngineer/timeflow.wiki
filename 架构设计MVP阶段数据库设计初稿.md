# TimeFlow MVP 数据库设计

## 1. 文档目的

本文定义 TimeFlow MVP 阶段的 PostgreSQL 数据库结构，为后续函数级接口和 API 设计提供稳定的数据契约。

数据库只保存两类内容：

1. 用户确认后的业务事实，例如日程、待办、子任务和执行反馈。
2. 支撑主 Agent 编排、确认、审计和上下文管理所需的工作流记录。

子 Agent 不直接访问数据库。所有 AI 驱动的读取和写入都由主 Agent 调用公共数据模块完成。

## 2. 设计结论

### 2.1 业务事实与工作流记录分离

| 类型         | 表                                                                                                             | 说明                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 业务事实       | `users`、`user_profiles`、`long_goals`、`task_items`、`feedback_records`                                          | 系统对用户可见、会影响后续业务判断的数据               |
| 工作流记录      | `write_requests`、`operation_confirmations`、`replan_proposals`、`replan_proposal_changes`、`replan_applications` | 候选操作、确认状态和重排应用过程，不等同于最终事实          |
| 上下文记录      | `conversation_messages`                                                                                       | 保存单一对话框原文；最近 20 条只是读取策略，不是存储上限     |
| 画像记录       | `task_profile_observations`、`task_profile_snapshots`                                                          | 分离用户原始表达与 AI 归纳后的任务级画像             |
| Agent 运行摘要 | `agent_run_records`                                                                                           | 保存请求级 Agent 状态和链路定位信息，不保存完整 Prompt |
| 审计记录       | `audit_events`                                                                                                | 保存确认、写入、拒绝和安全拦截等关键业务事件             |

### 2.2 不纳入 MVP 核心库的内容

| 内容            | 处理方式                     | 原因                               |
| ------------- | ------------------------ | -------------------------------- |
| 消息通知记录        | 由前端实现保活提醒和轮询结果展示         | 当前约束明确消息推送不直接写业务数据库              |
| 对话原始图片 / 音频文件 | 由 OSS 对象存储保存，数据库只保存资源 URL | 避免把二进制文件写入业务库，便于前端展示和后续回溯      |
| 完整 Agent 调用日志 | 使用 LangSmith 等可观测平台      | 完整 Prompt、模型原文、token 和调用链不复制到业务库 |
| 复盘报告持久化       | MVP 先生成并展示，后续需要历史报告时再增加表 | 当前复盘主要是展示型结果                     |

## 3. 核心原则

### 3.1 确认不是一个布尔字段

不能把前端传入的 `is_confirmed = true` 当作写入凭证。每次业务写入都必须先创建一个 `write_requests`，其中保存待执行操作的完整结构化内容。用户确认后，创建与该请求绑定的 `operation_confirmations`。

写入事务必须完成以下检查：

1. 请求属于当前用户。
2. 请求状态为 `confirmed` 且未过期。
3. 确认时的 `payload_hash` 与当前请求一致。
4. 目标数据仍属于当前用户，且版本没有变化。
5. 使用幂等键防止同一请求重复执行。
6. 业务写入、审计记录和请求状态更新在同一个事务中完成。

SQL 脚本提供 `assert_confirmed_write` 函数，公共数据模块应在实际写入事务中调用它。

数据库本身无法识别当前调用者是否为“主 Agent”。生产部署时，应用连接角色不应拥有核心业务表的直接 `INSERT`、`UPDATE`、`DELETE` 权限，写入只能经过公共数据模块的 repository / service。SQL 文件没有擅自创建数据库用户和授权规则，因为实际用户名、连接池和部署环境尚未确定；这部分必须在部署配置中落实。

### 3.2 任务画像分为原始观察和派生快照

用户明确说出的习惯、可投入时间和重排原因，保存到 `task_profile_observations`。AI 对这些内容的归纳结果保存到 `task_profile_snapshots`。

任务级画像快照属于派生结果。按照“业务事实写入必须确认”的原则，新的快照也必须有确认请求；但原始用户消息和审计事件属于系统运行记录，可以自动保存。

### 3.3 重排方案不直接修改事项

`replan_proposals` 只保存候选方案，`replan_proposal_changes` 保存每一个新增、修改或删除动作。用户确认后，主 Agent 才能在一个事务中应用这些变更。

每个修改和删除动作都记录 `expected_item_version`。如果用户确认前事项已被修改，应用必须失败并要求重新生成方案。

### 3.4 所有用户数据都带用户归属

每个用户拥有的表都保存 `user_id`。跨表引用尽量使用 `(user_id, id)` 复合外键，避免只拿到一个 UUID 时发生跨用户关联。

## 4. 实体关系

```text
users
  ├── 1:1 user_profiles
  ├── 1:N long_goals
  │       └── 1:N task_items(item_type = subtask)
  ├── 1:N task_items(item_type = schedule / todo)
  ├── 1:N feedback_records ── N:1 task_items
  ├── 1:N conversation_messages
  ├── 1:N write_requests
  │       └── 1:1 operation_confirmations
  ├── 1:N replan_proposals
  │       └── 1:N replan_proposal_changes
  │               └── N:1 task_items（新增动作除外）
  ├── 1:N task_profile_observations
  ├── 1:N task_profile_snapshots
  ├── 1:N agent_run_records
  └── 1:N audit_events
```

### 4.1 表关系清单

| 主表                       | 从表                              | 关系  | 外键约束                                       | 业务含义                        |
| ------------------------ | ------------------------------- | --- | ------------------------------------------ | --------------------------- |
| `users`                  | `user_profiles`                 | 1:1 | `user_profiles.user_id`                    | 用户基础画像表单                    |
| `users`                  | `long_goals`                    | 1:N | `long_goals.user_id`                       | 用户拥有的长期目标                   |
| `users`                  | `task_items`                    | 1:N | `task_items.user_id`                       | 用户拥有的日程、待办和子任务              |
| `long_goals`             | `task_items`                    | 1:N | `task_items.(user_id,long_goal_id)`        | 子任务必须归属于长目标                 |
| `task_items`             | `feedback_records`              | 1:N | `feedback_records.(user_id,item_id)`       | 一个事项可有多次执行反馈                |
| `users`                  | `conversation_messages`         | 1:N | `conversation_messages.user_id`            | 单一对话框中的原始消息                |
| `users`                  | `write_requests`                | 1:N | `write_requests.user_id`                   | 待确认或已执行的写入请求                |
| `write_requests`         | `operation_confirmations`       | 1:1 | `operation_confirmations.write_request_id` | 用户对精确操作内容的决定                |
| `replan_proposals`       | `replan_proposal_changes`       | 1:N | `proposal_id`                              | 重排方案中的具体变更                  |
| `replan_proposals`       | `replan_applications`           | 1:1 | `proposal_id`                              | 重排方案的最终应用结果                 |
| `long_goals`             | `task_profile_observations`     | 1:N | `(user_id,long_goal_id)`                   | 长任务相关的原始画像输入                |
| `long_goals`             | `task_profile_snapshots`        | 1:N | `(user_id,long_goal_id)`                   | 任务级画像派生快照                   |
| `users`                  | `agent_run_records`             | 1:N | `agent_run_records.user_id`                | Agent 请求级运行摘要                  |
| `users`                  | `audit_events`                  | 1:N | `audit_events.user_id`                     | 业务确认、写入和拦截审计                |

## 5. 表结构设计

### 5.1 `users` 用户表

| 字段                          | 类型            | 非空  | 说明                         |
| --------------------------- | ------------- | --- | -------------------------- |
| `id`                        | `uuid`        | 是   | 用户主键                       |
| `business_user_id`          | `text`        | 是   | 业务生成的用户唯一 ID，用于系统内外稳定识别用户 |
| `email`                     | `text`        | 是   | 登录邮箱，大小写不敏感唯一              |
| `password_hash`             | `text`        | 是   | 只保存密码哈希，不保存明文密码            |
| `display_name`              | `text`        | 否   | 用户显示名称                     |
| `timezone`                  | `text`        | 是   | IANA 时区，默认 `Asia/Shanghai` |
| `status`                    | `user_status` | 是   | `active`、`disabled`        |
| `created_at` / `updated_at` | `timestamptz` | 是   | 创建和更新时间                    |

### 5.2 `user_profiles` 用户主动画像

| 字段             | 类型               | 非空  | 说明                                        |
| -------------- | ---------------- | --- | ----------------------------------------- |
| `user_id`      | `uuid`           | 是   | 主键，同时关联用户                                 |
| `profile_data` | `jsonb`          | 是   | 用户主动填写的原始画像字段                             |
| `version`      | `integer`        | 是   | 乐观锁版本                                     |
| `source`       | `profile_source` | 是   | 当前仅允许 `user_form` 或 `user_explicit_input` |
| `updated_at`   | `timestamptz`    | 是   | 更新时间                                      |

### 5.3 `long_goals` 长期目标

| 字段                         | 类型            | 非空  | 说明          |
| -------------------------- | ------------- | --- | ----------- |
| `id`                       | `uuid`        | 是   | 长目标主键       |
| `user_id`                  | `uuid`        | 是   | 所属用户        |
| `title`                    | `text`        | 是   | 目标名称        |
| `description`              | `text`        | 否   | 目标描述        |
| `plan_overview`            | `text`        | 否   | AI 生成的全周期粗略规划说明，仅用于宏观展示 |
| `start_at` / `deadline_at` | `timestamptz` | 否   | 起止时间        |
| `status`                   | `goal_status` | 是   | 目标状态        |
| `version`                  | `integer`     | 是   | 修改时使用的乐观锁版本 |
| `is_deleted`               | `boolean`     | 是   | 是否已软删除      |
| `deleted_at`               | `timestamptz` | 否   | 软删除时间       |

`plan_overview` 是展示型文本，不作为执行事实来源。真正进入今日事项、反馈和重排的可执行任务，只来自 `task_items(item_type = subtask)`。

### 5.4 `task_items` 统一事项表

`item_type` 为 `schedule`、`todo` 或 `subtask`。日程、待办和子任务共享主键空间，反馈可以通过一个受外键保护的 `item_id` 指向任意一种事项。

| 字段                    | 类型            | 非空   | 说明                  |
| --------------------- | ------------- | ---- | ------------------- |
| `id`                  | `uuid`        | 是    | 事项主键                |
| `user_id`             | `uuid`        | 是    | 所属用户                |
| `item_type`           | `item_type`   | 是    | 日程、待办或子任务           |
| `long_goal_id`        | `uuid`        | 条件必填 | 只有子任务允许填写，且必须属于当前用户 |
| `title`               | `text`        | 是    | 事项标题                |
| `description`         | `text`        | 否    | 事项描述                |
| `start_at` / `end_at` | `timestamptz` | 条件必填 | 日程时间范围              |
| `due_at`              | `timestamptz` | 否    | 待办或子任务截止时间          |
| `status`              | `item_status` | 是    | 计划中、进行中、已完成等        |
| `version`             | `integer`     | 是    | 乐观锁版本               |
| `is_deleted`          | `boolean`     | 是    | 是否已软删除              |
| `deleted_at`          | `timestamptz` | 否    | 软删除时间               |

数据库触发器会阻止以下非法数据：非子任务关联长目标、子任务未关联长目标、日程缺少时间范围、日程结束时间早于开始时间。

任务不再设计独立父子层级。系统唯一的任务分级关系是：长期目标通过 `long_goal_id` 拥有子任务。

### 5.5 `feedback_records` 执行反馈

反馈是不可变事件，不直接修改 `task_items.status`。

| 字段                    | 类型                | 非空  | 说明                |
| --------------------- | ----------------- | --- | ----------------- |
| `id`                  | `uuid`            | 是   | 反馈主键              |
| `user_id` / `item_id` | `uuid`            | 是   | 反馈所属用户和目标事项       |
| `execution_status`    | `feedback_status` | 是   | 完成、未完成、延期、取消、部分完成 |
| `raw_feedback`        | `text`            | 是   | 用户原始反馈            |
| `normalized_feedback` | `text`            | 是   | Agent 规范化后的文本     |
| `duration_minutes`    | `integer`         | 否   | 实际耗时，不能小于 0       |
| `occurred_at`         | `timestamptz`     | 是   | 反馈对应的执行时间         |
| `confirmation_id`     | `uuid`            | 是   | 对应的用户确认记录         |
| `created_at`          | `timestamptz`     | 是   | 落盘时间              |

### 5.6 `write_requests` 和 `operation_confirmations`

`write_requests` 保存完整候选操作，`operation_confirmations` 保存用户决定。两者一对一绑定。

`write_requests` 表结构：

| 字段                          | 类型                     | 非空  | 说明                                |
| --------------------------- | ---------------------- | --- | --------------------------------- |
| `id`                        | `uuid`                 | 是   | 写入请求主键                            |
| `user_id`                   | `uuid`                 | 是   | 所属用户                              |
| `action`                    | `write_action`         | 是   | 待执行写入动作；包括创建、更新、删除、追加反馈、保存画像、应用方案等 |
| `target_type`               | `text`                 | 否   | 目标对象类型，例如 `task_item`、`long_goal` |
| `target_id`                 | `uuid`                 | 否   | 目标对象 ID；新增动作可为空                   |
| `payload`                   | `jsonb`                | 是   | 待确认的完整结构化操作内容                     |
| `payload_hash`              | `text`                 | 是   | 数据库根据 `payload` 生成的哈希             |
| `idempotency_key`           | `text`                 | 是   | 幂等键，防止重复应用                        |
| `status`                    | `write_request_status` | 是   | 待确认、已确认、已拒绝、已应用等                  |
| `base_version`              | `integer`              | 否   | 写入基于的目标对象版本                       |
| `trace_id`                  | `text`                 | 否   | 外部观测链路 ID                         |
| `expires_at`                | `timestamptz`          | 是   | 确认请求过期时间                          |
| `created_at` / `updated_at` | `timestamptz`          | 是   | 创建和更新时间                           |

`action` 是写入动作枚举。除新增、修改、删除、追加反馈和画像保存外，新增 `apply` 用于通用“应用确认后的变更”场景；当前重排应用仍兼容 `apply_replan`，后续新接口优先使用 `apply`。

`operation_confirmations` 表结构：

| 字段 | 类型 | 非空 | 说明 |
| --- | --- | --- | --- |
| `id` | `uuid` | 是 | 确认记录主键 |
| `write_request_id` | `uuid` | 是 | 关联写入请求，唯一 |
| `user_id` | `uuid` | 是 | 确认用户 |
| `payload_hash` | `text` | 是 | 用户确认时对应的操作哈希 |
| `decision` | `confirmation_decision` | 是 | 确认或拒绝 |
| `decided_at` | `timestamptz` | 是 | 用户做出决定的时间 |
| `client_event_id` | `text` | 否 | 前端确认事件 ID |

`payload_hash` 由数据库根据 `payload` 自动生成，不能由前端直接伪造。确认触发器会检查用户和哈希是否一致。

### 5.7 `replan_proposals`、`replan_proposal_changes`、`replan_applications`

`replan_proposals` 保存重排候选方案，不直接修改事项。

| 字段                          | 类型                | 非空  | 说明             |
| --------------------------- | ----------------- | --- | -------------- |
| `id`                        | `uuid`            | 是   | 重排方案主键         |
| `user_id`                   | `uuid`            | 是   | 所属用户           |
| `long_goal_id`              | `uuid`            | 否   | 关联长目标；全局重排时可为空 |
| `trigger_request_id`        | `uuid`            | 否   | 触发该方案的写入请求     |
| `input_snapshot`            | `jsonb`           | 是   | 生成方案时使用的输入快照   |
| `input_snapshot_hash`       | `text`            | 是   | 输入快照哈希         |
| `proposal_summary`          | `jsonb`           | 是   | 重排方案摘要         |
| `status`                    | `proposal_status` | 是   | 草稿、待确认、已应用、冲突等 |
| `created_at` / `updated_at` | `timestamptz`     | 是   | 创建和更新时间        |

`replan_proposal_changes` 保存方案中的每个具体变更。

| 字段 | 类型 | 非空 | 说明 |
| --- | --- | --- | --- |
| `id` | `uuid` | 是 | 变更记录主键 |
| `proposal_id` | `uuid` | 是 | 所属重排方案 |
| `user_id` | `uuid` | 是 | 所属用户 |
| `item_id` | `uuid` | 条件必填 | 修改或删除时必填；新增动作为空 |
| `action` | `proposal_change_action` | 是 | 新增、修改或删除 |
| `expected_item_version` | `integer` | 条件必填 | 修改或删除时必填，用于版本校验 |
| `before_snapshot` | `jsonb` | 否 | 变更前快照 |
| `after_snapshot` | `jsonb` | 是 | 变更后快照；删除动作也保存预期结果 |
| `sort_order` | `integer` | 是 | 方案内变更顺序 |

`replan_applications` 保存方案被确认后的应用结果。

| 字段                 | 类型            | 非空  | 说明            |
| ------------------ | ------------- | --- | ------------- |
| `id`               | `uuid`        | 是   | 应用记录主键        |
| `proposal_id`      | `uuid`        | 是   | 被应用的重排方案      |
| `user_id`          | `uuid`        | 是   | 所属用户          |
| `write_request_id` | `uuid`        | 是   | 应用重排对应的确认写入请求 |
| `applied_at`       | `timestamptz` | 是   | 应用时间          |
| `result`           | `jsonb`       | 是   | 应用结果摘要        |

重排方案本身可以在用户确认前保存，因为它是工作流候选，不是最终业务事实。真正修改事项时必须通过 `write_requests.action = apply` 的确认请求。SQL 中保留 `apply_replan` 作为历史兼容枚举，但后续新接口优先使用 `apply`。

### 5.8 对话表

`conversation_messages` 表结构：

| 字段              | 类型               | 非空  | 说明             |
| --------------- | ---------------- | --- | -------------- |
| `id`            | `uuid`           | 是   | 消息主键           |
| `user_id`       | `uuid`           | 是   | 所属用户           |
| `message_index` | `integer`        | 是   | 用户单一对话框内的消息序号  |
| `role`          | `message_role`   | 是   | 用户、助手、系统或工具    |
| `modality`      | `input_modality` | 否   | 文本、语音识别或图片 OCR |
| `raw_content`   | `text`           | 是   | 原始消息内容         |
| `source_url`    | `text`           | 否   | 对话原始图片或音频在 OSS 中的资源 URL；纯文本消息为空 |
| `metadata`      | `jsonb`          | 是   | 额外元数据          |
| `created_at`    | `timestamptz`    | 是   | 创建时间           |

MVP 阶段只有一个全局对话框，因此不单独设计会话表。`conversation_messages` 保存原始消息、输入模态和原始媒体资源 URL。语音输入时，`raw_content` 保存 ASR 文本，`source_url` 保存原始音频 URL；图片输入时，`raw_content` 保存 OCR 文本，`source_url` 保存原始图片 URL。主 Agent 查询最近 20 条消息时，应按 `message_index` 倒序查询，再按正序交给 Agent，不能直接把 20 条数据库行当成永久上下文。

### 5.9 任务级画像表

`task_profile_observations` 保存用户明确表达的任务级习惯和约束，只追加，不覆盖。

| 字段                       | 类型                           | 非空  | 说明                                                               |
| ------------------------ | ---------------------------- | --- | ---------------------------------------------------------------- |
| `id`                     | `uuid`                       | 是   | 原始观察主键                                                           |
| `user_id`                | `uuid`                       | 是   | 所属用户                                                             |
| `long_goal_id`           | `uuid`                       | 是   | 所属长目标                                                            |
| `source`                 | `profile_observation_source` | 是   | 来源类型：`user_explicit_input` 表示用户主动表达；`replan_reason` 表示重排时给出的修改原因 |
| `raw_text`               | `text`                       | 是   | 用户原始表达                                                           |
| `structured_observation` | `jsonb`                      | 是   | 结构化观察内容                                                          |
| `source_message_id`      | `uuid`                       | 否   | 来源对话消息                                                           |
| `created_at`             | `timestamptz`                | 是   | 创建时间                                                             |
|                          |                              |     |                                                                  |

`task_profile_snapshots` 保存 AI 归纳后的当前任务级画像，必须经过用户确认。

| 字段 | 类型 | 非空 | 说明 |
| --- | --- | --- | --- |
| `id` | `uuid` | 是 | 画像快照主键 |
| `user_id` | `uuid` | 是 | 所属用户 |
| `long_goal_id` | `uuid` | 是 | 所属长目标 |
| `profile_summary` | `jsonb` | 是 | AI 归纳后的画像内容 |
| `version` | `integer` | 是 | 画像快照版本 |
| `confirmation_id` | `uuid` | 是 | 用户确认记录 |
| `is_current` | `boolean` | 是 | 是否为当前有效快照 |
| `created_at` | `timestamptz` | 是 | 创建时间 |

### 5.10 `audit_events`

`audit_events` 保存业务确认、写入、拒绝和安全拦截等关键事件，是系统自己的业务审计层。

| 字段                 | 类型                 | 非空  | 说明            |
| ------------------ | ------------------ | --- | ------------- |
| `id`               | `uuid`             | 是   | 审计事件主键        |
| `user_id`          | `uuid`             | 否   | 关联用户；系统级事件可为空 |
| `event_type`       | `audit_event_type` | 是   | 审计事件类型        |
| `agent_run_id`     | `uuid`             | 否   | 关联 Agent 运行摘要 |
| `write_request_id` | `uuid`             | 否   | 关联写入请求        |
| `target_type`      | `text`             | 否   | 目标对象类型        |
| `target_id`        | `uuid`             | 否   | 目标对象 ID       |
| `trace_id`         | `text`             | 否   | 外部观测链路 ID     |
| `details`          | `jsonb`            | 是   | 审计详情          |
| `occurred_at`      | `timestamptz`      | 是   | 事件发生时间        |

至少记录以下事件：

- 用户确认或取消
- 数据写入成功或失败
- 写入因越权、版本冲突或确认过期而被拒绝
- 提示词注入或危险数据库动作被拦截

Agent 的完整 Prompt、模型响应和 token 统计由 LangSmith 等平台管理，系统数据库不复制这些内容。

### 5.11 `agent_run_records`

该表不是完整 Agent 调用日志，而是系统自有的最小运行摘要，用于在 LangSmith 不可用、数据过期或需要从业务请求反查 Agent 状态时提供基本线索。

| 字段 | 类型 | 非空 | 说明 |
| --- | --- | --- | --- |
| `id` | `uuid` | 是 | 本次 Agent 运行 ID |
| `user_id` | `uuid` | 是 | 所属用户 |
| `source_message_id` | `uuid` | 否 | 触发本次运行的消息 |
| `correlation_id` | `uuid` | 是 | 一次用户请求的关联 ID；一次请求可以有多个 Agent 运行 |
| `trace_id` | `text` | 否 | 外部观测平台链路 ID |
| `component_name` | `text` | 是 | 主 Agent、上下文处理、具体子 Agent 等组件名 |
| `function_name` | `text` | 否 | 调用的函数名 |
| `status` | `agent_run_status` | 是 | 开始、成功、失败、拦截 |
| `error_code` | `text` | 否 | 失败或拦截时的错误代码 |
| `started_at` / `finished_at` | `timestamptz` | 条件必填 | 开始时间必填；结束时间在完成后填写 |
| `created_at` | `timestamptz` | 是 | 记录创建时间 |

两层记录的职责如下：

| 层级 | 保存位置 | 保存内容 | 目的 |
| --- | --- | --- | --- |
| Agent 可观测层 | LangSmith 等平台 | 完整 Prompt、模型输出、token、调用链、详细耗时 | 调试、回放、评估 |
| Agent 运行摘要层 | 系统数据库 `agent_run_records` | 运行组件、函数、状态、`trace_id`、触发消息定位 | 请求级追踪和平台不可用时的基本定位 |
| 业务审计层 | 系统数据库 `audit_events` | 用户确认、写入动作、目标 ID、操作人、结果、安全拦截 | 追责、合规和事实一致性 |

`agent_run_records` 和 `audit_events` 都应携带相同的 `correlation_id` 或 `trace_id`，但二者不能互相替代。前者回答“Agent 怎么运行”，后者回答“系统最终做了什么”。

## 6. 索引与约束

脚本已经实现以下约束：

1. 所有核心表使用 UUID 主键。
2. 所有用户数据按 `user_id` 建立查询索引。
3. 事项查询按用户、时间和类型建立索引。
4. 反馈目标使用复合外键，不能指向其他用户事项。
5. 写请求使用幂等键唯一约束。
6. 写请求确认使用一对一唯一约束。
7. 事项和长目标使用 `version` 实现乐观锁。
8. 事项时间、耗时和画像版本具有数据库检查约束。
9. 关键删除采用软删除，软删除表同时保存 `is_deleted` 和 `deleted_at`，不破坏反馈和审计关联。
10. Agent 运行摘要和业务审计分别保存，避免把第三方观测平台当作业务事实来源。

## 7. 写入事务约定

公共数据模块执行业务写入时，必须使用如下事务顺序：

```text
BEGIN
→ 调用 assert_confirmed_write(user_id, write_request_id, payload_hash)
→ 校验目标归属和 expected_version
→ 执行业务表 INSERT / UPDATE
→ 写入 audit_events
→ 将 write_requests.status 更新为 applied
COMMIT
```

任何一步失败都必须回滚。业务代码不得接收一个孤立的 `is_confirmed` 布尔值作为写入凭证。

`assert_confirmed_write` 解决的是确认状态、用户归属、精确载荷和过期时间校验；它不替代数据库账号权限、API 身份认证和公共数据模块的业务白名单。生产环境还需要限制可执行的 `write_action` 与目标表映射，禁止把用户输入直接拼接成 SQL。

## 8. 后续接口设计必须遵守的边界

数据库设计完成后，函数级和 API 级接口应继续遵守：

1. 生成候选和确认落盘必须是两个函数。
2. 写入函数必须接收 `write_request_id`，不能只接收 `is_confirmed`。
3. 更新和删除必须接收 `expected_version`。
4. 反馈函数必须接收真实的 `item_id`，不能接收模糊名称作为最终写入目标。
5. 重排应用必须接收 `proposal_id` 和确认请求 ID，并以事务方式执行。
6. 查询函数必须隐含当前用户范围，禁止让前端直接传入任意用户 ID 访问数据。

```
数据库脚本
-- TimeFlow MVP PostgreSQL schema
--
-- This file creates tables and constraints inside the timeflow schema.
-- Create the database separately as a PostgreSQL administrator:
--   CREATE DATABASE timeflow_mvp;
-- Then connect to timeflow_mvp and execute this file:
--   \c timeflow_mvp
--   psql -d timeflow_mvp -f 数据库设计.sql
--
-- The application role should not receive direct INSERT/UPDATE/DELETE access
-- to business tables. Grant write access only through the common data module
-- repository or controlled database functions after deployment roles are known.

CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE SCHEMA IF NOT EXISTS timeflow;
SET search_path TO timeflow, public;

DO $$
BEGIN
    CREATE TYPE user_status AS ENUM ('active', 'disabled');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE profile_source AS ENUM ('user_form', 'user_explicit_input');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE goal_status AS ENUM ('active', 'completed', 'paused', 'cancelled', 'archived');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE item_type AS ENUM ('schedule', 'todo', 'subtask');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE item_status AS ENUM ('planned', 'in_progress', 'completed', 'cancelled', 'deferred');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE feedback_status AS ENUM ('completed', 'not_completed', 'partially_completed', 'deferred', 'cancelled');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE write_action AS ENUM (
        'create_goal', 'update_goal', 'delete_goal',
        'create_item', 'update_item', 'delete_item',
        'append_feedback', 'update_user_profile',
        'save_task_profile_snapshot', 'apply', 'apply_replan'
    );
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE write_request_status AS ENUM ('pending', 'confirmed', 'rejected', 'expired', 'applied', 'failed');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE confirmation_decision AS ENUM ('confirmed', 'rejected');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE proposal_status AS ENUM ('draft', 'pending_confirmation', 'confirmed', 'applied', 'rejected', 'expired', 'conflict', 'failed');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE proposal_change_action AS ENUM ('create', 'update', 'delete');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE profile_observation_source AS ENUM ('user_explicit_input', 'replan_reason');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE message_role AS ENUM ('user', 'assistant', 'system', 'tool');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE input_modality AS ENUM ('text', 'voice_asr', 'image_ocr');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE agent_run_status AS ENUM ('started', 'succeeded', 'failed', 'blocked');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

DO $$
BEGIN
    CREATE TYPE audit_event_type AS ENUM (
        'confirmation_created', 'confirmation_rejected',
        'write_succeeded', 'write_failed', 'write_rejected',
        'security_blocked', 'version_conflict'
    );
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

CREATE TABLE IF NOT EXISTS users (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    business_user_id text NOT NULL,
    email           text NOT NULL,
    password_hash   text NOT NULL,
    display_name    text,
    timezone        text NOT NULL DEFAULT 'Asia/Shanghai',
    status          user_status NOT NULL DEFAULT 'active',
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT users_business_user_id_not_blank CHECK (length(btrim(business_user_id)) > 0),
    CONSTRAINT users_email_not_blank CHECK (length(btrim(email)) > 3),
    CONSTRAINT users_timezone_not_blank CHECK (length(btrim(timezone)) > 0)
);

CREATE UNIQUE INDEX IF NOT EXISTS users_business_user_id_uq ON users (business_user_id);
CREATE UNIQUE INDEX IF NOT EXISTS users_email_lower_uq ON users (lower(email));

CREATE TABLE IF NOT EXISTS user_profiles (
    user_id         uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    profile_data    jsonb NOT NULL DEFAULT '{}'::jsonb,
    version         integer NOT NULL DEFAULT 1,
    source          profile_source NOT NULL DEFAULT 'user_form',
    updated_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT user_profiles_version_positive CHECK (version > 0),
    CONSTRAINT user_profiles_data_object CHECK (jsonb_typeof(profile_data) = 'object')
);

CREATE TABLE IF NOT EXISTS long_goals (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title           text NOT NULL,
    description     text,
    plan_overview   text,
    start_at        timestamptz,
    deadline_at     timestamptz,
    status          goal_status NOT NULL DEFAULT 'active',
    version         integer NOT NULL DEFAULT 1,
    is_deleted      boolean NOT NULL DEFAULT false,
    deleted_at      timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT long_goals_title_not_blank CHECK (length(btrim(title)) > 0),
    CONSTRAINT long_goals_time_order CHECK (
        deadline_at IS NULL OR start_at IS NULL OR deadline_at >= start_at
    ),
    CONSTRAINT long_goals_version_positive CHECK (version > 0),
    CONSTRAINT long_goals_soft_delete_consistency CHECK (
        (is_deleted = false AND deleted_at IS NULL)
        OR
        (is_deleted = true AND deleted_at IS NOT NULL)
    ),
    CONSTRAINT long_goals_user_id_id_uq UNIQUE (user_id, id)
);

CREATE INDEX IF NOT EXISTS long_goals_user_status_idx
    ON long_goals (user_id, status, updated_at DESC)
    WHERE is_deleted = false;

CREATE TABLE IF NOT EXISTS task_items (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    item_type       item_type NOT NULL,
    long_goal_id    uuid,
    title           text NOT NULL,
    description     text,
    start_at        timestamptz,
    end_at          timestamptz,
    due_at          timestamptz,
    status          item_status NOT NULL DEFAULT 'planned',
    version         integer NOT NULL DEFAULT 1,
    is_deleted      boolean NOT NULL DEFAULT false,
    deleted_at      timestamptz,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT task_items_title_not_blank CHECK (length(btrim(title)) > 0),
    CONSTRAINT task_items_version_positive CHECK (version > 0),
    CONSTRAINT task_items_user_id_id_uq UNIQUE (user_id, id),
    CONSTRAINT task_items_goal_fk FOREIGN KEY (user_id, long_goal_id)
        REFERENCES long_goals (user_id, id),
    CONSTRAINT task_items_soft_delete_consistency CHECK (
        (is_deleted = false AND deleted_at IS NULL)
        OR
        (is_deleted = true AND deleted_at IS NOT NULL)
    )
);

CREATE INDEX IF NOT EXISTS task_items_user_time_idx
    ON task_items (user_id, start_at, end_at)
    WHERE is_deleted = false;

CREATE INDEX IF NOT EXISTS task_items_user_type_status_idx
    ON task_items (user_id, item_type, status, updated_at DESC)
    WHERE is_deleted = false;

CREATE INDEX IF NOT EXISTS task_items_goal_idx
    ON task_items (user_id, long_goal_id, due_at)
    WHERE is_deleted = false;

CREATE OR REPLACE FUNCTION validate_task_item_relations()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.item_type = 'subtask' THEN
        IF NEW.long_goal_id IS NULL THEN
            RAISE EXCEPTION 'subtask must belong to a long goal';
        END IF;
    ELSE
        IF NEW.long_goal_id IS NOT NULL THEN
            RAISE EXCEPTION 'only subtasks may reference a long goal';
        END IF;
    END IF;

    IF NEW.item_type = 'schedule' THEN
        IF NEW.start_at IS NULL OR NEW.end_at IS NULL THEN
            RAISE EXCEPTION 'schedule requires start_at and end_at';
        END IF;
        IF NEW.end_at <= NEW.start_at THEN
            RAISE EXCEPTION 'schedule end_at must be later than start_at';
        END IF;
    ELSE
        IF NEW.start_at IS NOT NULL AND NEW.end_at IS NOT NULL AND NEW.end_at <= NEW.start_at THEN
            RAISE EXCEPTION 'task item end_at must be later than start_at';
        END IF;
    END IF;

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS task_items_validate_relations ON task_items;
CREATE TRIGGER task_items_validate_relations
BEFORE INSERT OR UPDATE ON task_items
FOR EACH ROW EXECUTE FUNCTION validate_task_item_relations();

CREATE TABLE IF NOT EXISTS conversation_messages (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    message_index   integer NOT NULL,
    role            message_role NOT NULL,
    modality        input_modality,
    raw_content     text NOT NULL,
    source_url      text,
    metadata        jsonb NOT NULL DEFAULT '{}'::jsonb,
    created_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT conversation_messages_user_id_id_uq UNIQUE (user_id, id),
    CONSTRAINT conversation_messages_index_positive CHECK (message_index > 0),
    CONSTRAINT conversation_messages_user_index_uq UNIQUE (user_id, message_index),
    CONSTRAINT conversation_messages_source_url_not_blank CHECK (
        source_url IS NULL OR length(btrim(source_url)) > 0
    ),
    CONSTRAINT conversation_messages_source_url_consistency CHECK (
        COALESCE((modality = 'text' AND source_url IS NULL), false)
        OR
        COALESCE((modality IN ('voice_asr', 'image_ocr') AND source_url IS NOT NULL), false)
        OR
        (modality IS NULL AND source_url IS NULL)
    ),
    CONSTRAINT conversation_messages_metadata_object CHECK (jsonb_typeof(metadata) = 'object')
);

CREATE INDEX IF NOT EXISTS conversation_messages_window_idx
    ON conversation_messages (user_id, message_index DESC);

CREATE TABLE IF NOT EXISTS agent_run_records (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    source_message_id   uuid,
    correlation_id      uuid NOT NULL,
    trace_id            text,
    component_name      text NOT NULL,
    function_name       text,
    status              agent_run_status NOT NULL DEFAULT 'started',
    error_code          text,
    started_at          timestamptz NOT NULL DEFAULT now(),
    finished_at         timestamptz,
    created_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT agent_run_records_message_fk FOREIGN KEY (user_id, source_message_id)
        REFERENCES conversation_messages (user_id, id) ON DELETE SET NULL,
    CONSTRAINT agent_run_records_component_not_blank CHECK (length(btrim(component_name)) > 0),
    CONSTRAINT agent_run_records_time_order CHECK (
        finished_at IS NULL OR finished_at >= started_at
    ),
    CONSTRAINT agent_run_records_user_id_id_uq UNIQUE (user_id, id)
);

CREATE INDEX IF NOT EXISTS agent_run_records_correlation_idx
    ON agent_run_records (user_id, correlation_id, started_at);

CREATE INDEX IF NOT EXISTS agent_run_records_trace_idx
    ON agent_run_records (trace_id)
    WHERE trace_id IS NOT NULL;

CREATE TABLE IF NOT EXISTS write_requests (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    action          write_action NOT NULL,
    target_type     text,
    target_id       uuid,
    payload         jsonb NOT NULL,
    payload_hash    text NOT NULL,
    idempotency_key text NOT NULL,
    status          write_request_status NOT NULL DEFAULT 'pending',
    base_version    integer,
    trace_id        text,
    expires_at      timestamptz NOT NULL DEFAULT (now() + interval '10 minutes'),
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT write_requests_payload_object CHECK (jsonb_typeof(payload) IN ('object', 'array')),
    CONSTRAINT write_requests_payload_hash_not_blank CHECK (length(btrim(payload_hash)) > 0),
    CONSTRAINT write_requests_idempotency_not_blank CHECK (length(btrim(idempotency_key)) > 0),
    CONSTRAINT write_requests_base_version_positive CHECK (base_version IS NULL OR base_version > 0),
    CONSTRAINT write_requests_user_id_id_uq UNIQUE (user_id, id),
    CONSTRAINT write_requests_user_id_idempotency_uq UNIQUE (user_id, idempotency_key)
);

CREATE OR REPLACE FUNCTION set_write_request_payload_hash()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND OLD.status <> 'pending' AND NEW.payload IS DISTINCT FROM OLD.payload THEN
        RAISE EXCEPTION 'payload cannot change after write request leaves pending state';
    END IF;

    NEW.payload_hash := encode(digest(NEW.payload::text, 'sha256'), 'hex');
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS write_requests_payload_hash ON write_requests;
CREATE TRIGGER write_requests_payload_hash
BEFORE INSERT OR UPDATE OF payload ON write_requests
FOR EACH ROW EXECUTE FUNCTION set_write_request_payload_hash();

CREATE TABLE IF NOT EXISTS operation_confirmations (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    write_request_id uuid NOT NULL UNIQUE,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    payload_hash    text NOT NULL,
    decision        confirmation_decision NOT NULL,
    decided_at      timestamptz NOT NULL DEFAULT now(),
    client_event_id text,
    CONSTRAINT operation_confirmations_request_fk FOREIGN KEY (user_id, write_request_id)
        REFERENCES write_requests (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT operation_confirmations_hash_not_blank CHECK (length(btrim(payload_hash)) > 0),
    CONSTRAINT operation_confirmations_user_id_id_uq UNIQUE (user_id, id)
);

CREATE OR REPLACE FUNCTION validate_operation_confirmation()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
    request_user_id uuid;
    request_hash text;
    request_status write_request_status;
    request_expires_at timestamptz;
BEGIN
    SELECT user_id, payload_hash, status, expires_at
      INTO request_user_id, request_hash, request_status, request_expires_at
      FROM write_requests
     WHERE id = NEW.write_request_id
     FOR UPDATE;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'write request does not exist';
    END IF;
    IF request_user_id <> NEW.user_id THEN
        RAISE EXCEPTION 'confirmation user does not match write request user';
    END IF;
    IF request_hash <> NEW.payload_hash THEN
        RAISE EXCEPTION 'confirmation payload hash does not match write request';
    END IF;
    IF request_status <> 'pending' THEN
        RAISE EXCEPTION 'write request is not pending';
    END IF;
    IF request_expires_at <= now() THEN
        UPDATE write_requests SET status = 'expired', updated_at = now()
         WHERE id = NEW.write_request_id;
        RAISE EXCEPTION 'write request has expired';
    END IF;

    UPDATE write_requests
       SET status = CASE WHEN NEW.decision = 'confirmed' THEN 'confirmed' ELSE 'rejected' END,
           updated_at = now()
     WHERE id = NEW.write_request_id;

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS operation_confirmations_validate ON operation_confirmations;
CREATE TRIGGER operation_confirmations_validate
BEFORE INSERT ON operation_confirmations
FOR EACH ROW EXECUTE FUNCTION validate_operation_confirmation();

CREATE OR REPLACE FUNCTION assert_confirmed_write(
    p_user_id uuid,
    p_write_request_id uuid,
    p_payload_hash text
)
RETURNS void
LANGUAGE plpgsql
AS $$
DECLARE
    request_status write_request_status;
    request_user_id uuid;
    request_hash text;
    request_expires_at timestamptz;
BEGIN
    SELECT user_id, payload_hash, status, expires_at
      INTO request_user_id, request_hash, request_status, request_expires_at
      FROM write_requests
     WHERE id = p_write_request_id
     FOR UPDATE;

    IF NOT FOUND OR request_user_id <> p_user_id THEN
        RAISE EXCEPTION 'write request does not belong to current user';
    END IF;
    IF request_hash <> p_payload_hash THEN
        RAISE EXCEPTION 'payload hash mismatch';
    END IF;
    IF request_status <> 'confirmed' THEN
        RAISE EXCEPTION 'write request is not confirmed';
    END IF;
    IF request_expires_at <= now() THEN
        UPDATE write_requests SET status = 'expired', updated_at = now()
         WHERE id = p_write_request_id;
        RAISE EXCEPTION 'confirmed write request has expired';
    END IF;
END;
$$;

CREATE TABLE IF NOT EXISTS feedback_records (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    item_id             uuid NOT NULL,
    execution_status    feedback_status NOT NULL,
    raw_feedback        text NOT NULL,
    normalized_feedback text NOT NULL,
    duration_minutes    integer,
    occurred_at         timestamptz NOT NULL,
    confirmation_id     uuid NOT NULL,
    created_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT feedback_records_item_fk FOREIGN KEY (user_id, item_id)
        REFERENCES task_items (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT feedback_records_confirmation_fk FOREIGN KEY (user_id, confirmation_id)
        REFERENCES operation_confirmations (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT feedback_records_duration_nonnegative CHECK (duration_minutes IS NULL OR duration_minutes >= 0),
    CONSTRAINT feedback_records_raw_not_blank CHECK (length(btrim(raw_feedback)) > 0),
    CONSTRAINT feedback_records_normalized_not_blank CHECK (length(btrim(normalized_feedback)) > 0),
    CONSTRAINT feedback_records_confirmation_uq UNIQUE (confirmation_id)
);

CREATE INDEX IF NOT EXISTS feedback_records_item_time_idx
    ON feedback_records (user_id, item_id, occurred_at DESC);

CREATE OR REPLACE FUNCTION validate_feedback_confirmation_action()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
    request_action write_action;
    request_target_type text;
    request_target_id uuid;
    confirmation_decision_value confirmation_decision;
BEGIN
    SELECT wr.action, wr.target_type, wr.target_id, oc.decision
      INTO request_action, request_target_type, request_target_id, confirmation_decision_value
      FROM operation_confirmations oc
      JOIN write_requests wr ON wr.id = oc.write_request_id
     WHERE oc.user_id = NEW.user_id
       AND oc.id = NEW.confirmation_id;

    IF NOT FOUND OR request_action <> 'append_feedback' OR confirmation_decision_value <> 'confirmed' THEN
        RAISE EXCEPTION 'feedback confirmation must be for append_feedback';
    END IF;
    IF request_target_type IS NOT NULL AND request_target_type <> 'task_item' THEN
        RAISE EXCEPTION 'feedback confirmation target type must be task_item';
    END IF;
    IF request_target_id IS NOT NULL AND request_target_id <> NEW.item_id THEN
        RAISE EXCEPTION 'feedback target does not match confirmation target';
    END IF;

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS feedback_records_validate_confirmation ON feedback_records;
CREATE TRIGGER feedback_records_validate_confirmation
BEFORE INSERT ON feedback_records
FOR EACH ROW EXECUTE FUNCTION validate_feedback_confirmation_action();

CREATE TABLE IF NOT EXISTS replan_proposals (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    long_goal_id        uuid,
    trigger_request_id  uuid,
    input_snapshot      jsonb NOT NULL,
    input_snapshot_hash text NOT NULL,
    proposal_summary    jsonb NOT NULL,
    status              proposal_status NOT NULL DEFAULT 'draft',
    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT replan_proposals_goal_fk FOREIGN KEY (user_id, long_goal_id)
        REFERENCES long_goals (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT replan_proposals_request_fk FOREIGN KEY (user_id, trigger_request_id)
        REFERENCES write_requests (user_id, id) ON DELETE SET NULL,
    CONSTRAINT replan_proposals_input_object CHECK (jsonb_typeof(input_snapshot) = 'object'),
    CONSTRAINT replan_proposals_summary_object CHECK (jsonb_typeof(proposal_summary) = 'object'),
    CONSTRAINT replan_proposals_hash_not_blank CHECK (length(btrim(input_snapshot_hash)) > 0),
    CONSTRAINT replan_proposals_user_id_id_uq UNIQUE (user_id, id)
);

CREATE TABLE IF NOT EXISTS replan_proposal_changes (
    id                    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id           uuid NOT NULL,
    user_id               uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    item_id               uuid,
    action                proposal_change_action NOT NULL,
    expected_item_version integer,
    before_snapshot       jsonb,
    after_snapshot        jsonb NOT NULL,
    sort_order            integer NOT NULL,
    CONSTRAINT replan_changes_proposal_fk FOREIGN KEY (user_id, proposal_id)
        REFERENCES replan_proposals (user_id, id) ON DELETE CASCADE,
    CONSTRAINT replan_changes_item_fk FOREIGN KEY (user_id, item_id)
        REFERENCES task_items (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT replan_changes_sort_order_nonnegative CHECK (sort_order >= 0),
    CONSTRAINT replan_changes_expected_version_positive CHECK (
        expected_item_version IS NULL OR expected_item_version > 0
    ),
    CONSTRAINT replan_changes_before_object CHECK (
        before_snapshot IS NULL OR jsonb_typeof(before_snapshot) = 'object'
    ),
    CONSTRAINT replan_changes_after_object CHECK (jsonb_typeof(after_snapshot) = 'object'),
    CONSTRAINT replan_changes_action_target_check CHECK (
        (action = 'create' AND item_id IS NULL AND expected_item_version IS NULL AND before_snapshot IS NULL)
        OR
        (action IN ('update', 'delete') AND item_id IS NOT NULL AND expected_item_version IS NOT NULL)
    ),
    CONSTRAINT replan_changes_proposal_order_uq UNIQUE (proposal_id, sort_order)
);

CREATE TABLE IF NOT EXISTS replan_applications (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    proposal_id     uuid NOT NULL,
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    write_request_id uuid NOT NULL,
    applied_at      timestamptz NOT NULL DEFAULT now(),
    result          jsonb NOT NULL DEFAULT '{}'::jsonb,
    CONSTRAINT replan_applications_proposal_fk FOREIGN KEY (user_id, proposal_id)
        REFERENCES replan_proposals (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT replan_applications_request_fk FOREIGN KEY (user_id, write_request_id)
        REFERENCES write_requests (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT replan_applications_result_object CHECK (jsonb_typeof(result) = 'object'),
    CONSTRAINT replan_applications_proposal_uq UNIQUE (proposal_id),
    CONSTRAINT replan_applications_request_uq UNIQUE (write_request_id)
);

CREATE OR REPLACE FUNCTION validate_replan_application_request()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
    request_action write_action;
    request_target_type text;
    request_target_id uuid;
    request_status write_request_status;
BEGIN
    SELECT wr.action, wr.target_type, wr.target_id, wr.status
      INTO request_action, request_target_type, request_target_id, request_status
      FROM write_requests wr
     WHERE wr.user_id = NEW.user_id
       AND wr.id = NEW.write_request_id;

    IF NOT FOUND OR request_action NOT IN ('apply', 'apply_replan') OR request_status <> 'confirmed' THEN
        RAISE EXCEPTION 'replan application must use apply or apply_replan write request';
    END IF;
    IF request_target_type IS NOT NULL AND request_target_type <> 'replan_proposal' THEN
        RAISE EXCEPTION 'replan application target type must be replan_proposal';
    END IF;
    IF request_target_id IS NOT NULL AND request_target_id <> NEW.proposal_id THEN
        RAISE EXCEPTION 'replan application proposal does not match request target';
    END IF;

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS replan_applications_validate_request ON replan_applications;
CREATE TRIGGER replan_applications_validate_request
BEFORE INSERT ON replan_applications
FOR EACH ROW EXECUTE FUNCTION validate_replan_application_request();

CREATE TABLE IF NOT EXISTS task_profile_observations (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    long_goal_id        uuid NOT NULL,
    source              profile_observation_source NOT NULL,
    raw_text            text NOT NULL,
    structured_observation jsonb NOT NULL DEFAULT '{}'::jsonb,
    source_message_id   uuid,
    created_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT task_profile_observations_goal_fk FOREIGN KEY (user_id, long_goal_id)
        REFERENCES long_goals (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT task_profile_observations_message_fk FOREIGN KEY (user_id, source_message_id)
        REFERENCES conversation_messages (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT task_profile_observations_raw_not_blank CHECK (length(btrim(raw_text)) > 0),
    CONSTRAINT task_profile_observations_object CHECK (jsonb_typeof(structured_observation) = 'object'),
    CONSTRAINT task_profile_observations_user_id_id_uq UNIQUE (user_id, id)
);

CREATE INDEX IF NOT EXISTS task_profile_observations_goal_time_idx
    ON task_profile_observations (user_id, long_goal_id, created_at DESC);

CREATE TABLE IF NOT EXISTS task_profile_snapshots (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    long_goal_id    uuid NOT NULL,
    profile_summary jsonb NOT NULL,
    version         integer NOT NULL,
    confirmation_id uuid NOT NULL,
    is_current      boolean NOT NULL DEFAULT true,
    created_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT task_profile_snapshots_goal_fk FOREIGN KEY (user_id, long_goal_id)
        REFERENCES long_goals (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT task_profile_snapshots_confirmation_fk FOREIGN KEY (user_id, confirmation_id)
        REFERENCES operation_confirmations (user_id, id) ON DELETE RESTRICT,
    CONSTRAINT task_profile_snapshots_summary_object CHECK (jsonb_typeof(profile_summary) = 'object'),
    CONSTRAINT task_profile_snapshots_version_positive CHECK (version > 0),
    CONSTRAINT task_profile_snapshots_confirmation_uq UNIQUE (confirmation_id),
    CONSTRAINT task_profile_snapshots_user_id_id_uq UNIQUE (user_id, id),
    CONSTRAINT task_profile_snapshots_goal_version_uq UNIQUE (long_goal_id, version)
);

CREATE UNIQUE INDEX IF NOT EXISTS task_profile_snapshots_current_uq
    ON task_profile_snapshots (user_id, long_goal_id)
    WHERE is_current;

CREATE OR REPLACE FUNCTION validate_task_profile_snapshot_confirmation()
RETURNS trigger
LANGUAGE plpgsql
AS $$
DECLARE
    request_action write_action;
    request_target_type text;
    request_target_id uuid;
    confirmation_decision_value confirmation_decision;
    request_status write_request_status;
BEGIN
    SELECT wr.action, wr.target_type, wr.target_id, oc.decision, wr.status
      INTO request_action, request_target_type, request_target_id,
           confirmation_decision_value, request_status
      FROM operation_confirmations oc
      JOIN write_requests wr ON wr.id = oc.write_request_id
     WHERE oc.user_id = NEW.user_id
       AND oc.id = NEW.confirmation_id;

    IF NOT FOUND
       OR request_action <> 'save_task_profile_snapshot'
       OR confirmation_decision_value <> 'confirmed'
       OR request_status <> 'confirmed' THEN
        RAISE EXCEPTION 'task profile snapshot must use a confirmed profile write request';
    END IF;
    IF request_target_type IS NOT NULL AND request_target_type <> 'long_goal' THEN
        RAISE EXCEPTION 'task profile snapshot target type must be long_goal';
    END IF;
    IF request_target_id IS NOT NULL AND request_target_id <> NEW.long_goal_id THEN
        RAISE EXCEPTION 'task profile snapshot target does not match request target';
    END IF;

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS task_profile_snapshots_validate_confirmation ON task_profile_snapshots;
CREATE TRIGGER task_profile_snapshots_validate_confirmation
BEFORE INSERT ON task_profile_snapshots
FOR EACH ROW EXECUTE FUNCTION validate_task_profile_snapshot_confirmation();

CREATE TABLE IF NOT EXISTS audit_events (
    id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id           uuid REFERENCES users(id) ON DELETE SET NULL,
    event_type        audit_event_type NOT NULL,
    agent_run_id      uuid,
    write_request_id  uuid,
    target_type       text,
    target_id         uuid,
    trace_id          text,
    details           jsonb NOT NULL DEFAULT '{}'::jsonb,
    occurred_at       timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT audit_events_agent_run_fk FOREIGN KEY (user_id, agent_run_id)
        REFERENCES agent_run_records (user_id, id) ON DELETE SET NULL,
    CONSTRAINT audit_events_request_fk FOREIGN KEY (user_id, write_request_id)
        REFERENCES write_requests (user_id, id) ON DELETE SET NULL,
    CONSTRAINT audit_events_details_object CHECK (jsonb_typeof(details) = 'object')
);

CREATE INDEX IF NOT EXISTS audit_events_user_time_idx
    ON audit_events (user_id, occurred_at DESC);

CREATE INDEX IF NOT EXISTS audit_events_trace_idx
    ON audit_events (trace_id)
    WHERE trace_id IS NOT NULL;

-- Optional helper: the application must call this inside the same transaction as
-- the business write. The function locks the request row until the transaction ends.

COMMENT ON FUNCTION assert_confirmed_write(uuid, uuid, text) IS
'Validates ownership, exact payload hash, confirmation state and expiry for a write transaction.';

COMMENT ON TABLE task_profile_observations IS
'Raw user statements. Append-only; do not overwrite an earlier observation.';

COMMENT ON TABLE task_profile_snapshots IS
'AI-derived task profile snapshots. Each snapshot requires a user confirmation request.';

COMMENT ON TABLE replan_proposal_changes IS
'Individual replan operations with expected item versions. Applying them must be atomic.';

COMMENT ON TABLE agent_run_records IS
'Minimal request-level Agent execution summary. Full prompts and model outputs belong in LangSmith or an equivalent observability platform.';

COMMENT ON TABLE audit_events IS
'Authoritative business audit events. This table is not replaced by LangSmith.';

SET search_path TO public;

```