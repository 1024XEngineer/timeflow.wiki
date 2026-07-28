<!-- obsidian --><h1 data-heading="TimeFlow Backend 子目录边界约束">TimeFlow Backend 子目录边界约束</h1>
<h2 data-heading="1. 适用范围">1. 适用范围</h2>
<p>本文约束 <code>backend/src/timeflow/</code> 下各子目录的职责、依赖方向和禁止事项。</p>
<p>当前主要目录：</p>
<pre><code class="language-text">timeflow/
├── api/接口层
├── business/业务逻辑层
├── data/数据层
├── gateway/网关层
├── infrastructure/基础设施层
├── intelligence/智能理解层
└── main.py
</code></pre>
<h2 data-heading="2. 总体原则">2. 总体原则</h2>
<p>Backend 采用“业务核心在内，框架、数据库和外部服务在外”的依赖方向：</p>
<pre><code class="language-text">main.py（应用组装入口）
├── api ──────────> business
├── data ─────────> business
├── gateway ──────> business
├── intelligence ─> business
└── infrastructure ─> business（仅限基础能力 Port）
</code></pre>
<p>必须遵守以下规则：</p>
<ol>
<li><code>business</code> 是业务核心，不得依赖任何外层目录。</li>
<li><code>api</code>、<code>data</code>、<code>gateway</code>、<code>intelligence</code> 可以按各自章节的范围依赖<br>
<code>business</code>；<code>infrastructure</code> 仅可受限依赖基础能力 Port。</li>
<li>外层向业务层提供数据库、外部服务、智能解释、时间等能力时，必须实现<br>
<code>business</code> 定义的出站 Port；<code>api</code> 调用 <code>business</code> 公开的 Use Case、<br>
Command Handler 或 Query Handler，不直接调用具体适配器。</li>
<li>ORM Model、Repository 实现和数据库 Session 是 <code>data</code> 私有实现，不得泄漏到 <code>api</code> 或 <code>business</code>。</li>
<li>外部服务 SDK 的对象不得泄漏到业务层。</li>
<li>具体实现的创建和依赖组装集中在 <code>main.py</code> 或专门的 Composition Root。</li>
<li>一个业务数据表只能有一个明确的写入所有者。</li>
<li>跨模块读取使用 Query Port，跨模块修改使用 Command。</li>
<li>需要可靠投递的 Domain Event 必须在业务事务内写入 Outbox，事务提交后再由<br>
Dispatcher 发布；事务失败时不得发布成功事件。</li>
<li>AI、语音或自然语言产生的写操作只能形成候选，必须经过业务校验和用户确认。<br>
外部同步和系统任务可以不逐次交互确认，但必须经过授权范围、来源、版本、幂等和冲突检查。</li>
</ol>
<h3 data-heading="2.1 核心运行调用链">2.1 核心运行调用链</h3>
<p>目录依赖方向和运行时调用顺序不是一回事。智能写操作采用以下调用链：</p>
<pre><code class="language-text">API 接收语音或文本
    ↓
business Use Case 发起处理
    ↓
如果输入是语音，通过 SpeechRecognitionPort 调用 gateway 获得文本
    ↓
通过 IntentInterpreterPort 调用 intelligence 实现
    ↓
intelligence 通过 LLMProviderPort 调用 gateway 实现
    ↓
gateway 返回内部 DTO
    ↓
intelligence 校验模型输出并生成候选 Command
    ↓
business 校验权限、业务规则、版本和幂等条件
    ↓
用户确认候选
    ↓
business 执行 Command
    ↓
data 在事务中持久化，并记录需要可靠投递的 Outbox Event
</code></pre>
<p><code>business</code> 只依赖 Port，不知道 <code>intelligence</code>、<code>gateway</code> 或 <code>data</code> 的具体实现。<br>
所有 Port 与实现的绑定由 Composition Root 完成。</p>
<h3 data-heading="2.2 外部双向同步调用链">2.2 外部双向同步调用链</h3>
<p>外部同步不直接操作 Repository，必须转成业务 Command：</p>
<pre><code class="language-text">外部日历产生变化
    ↓
gateway 校验来源并转换为内部 Sync DTO
    ↓
business Sync Use Case 校验用户授权范围、映射关系、版本和幂等键
    ↓
business 生成并执行对应 Command
    ↓
data 在事务中保存业务数据、同步映射和 Outbox Event
    ↓
事务提交后发布后续同步或通知事件
</code></pre>
<p>外部同步不要求每次弹出用户确认，但不能绕过用户预先授予的同步范围和冲突策略。</p>
<hr>
<h2 data-heading="3. &#x60;api/&#x60;：HTTP 入站接口层">3. <code>api/</code>：HTTP 入站接口层</h2>
<h3 data-heading="3.1 负责什么">3.1 负责什么</h3>
<p><code>api</code> 负责把 HTTP 或 WebSocket 请求转换为业务调用，并把业务结果转换为对外响应。</p>
<p>可以包含：</p>
<ul>
<li>FastAPI Router 和接口路径；</li>
<li>HTTP 请求、响应 Pydantic Model；</li>
<li>Header、Path、Query 和 Body 参数解析；</li>
<li>身份认证上下文解析；</li>
<li>HTTP 层的格式校验；</li>
<li>FastAPI Dependency；</li>
<li>业务异常到 HTTP 状态码的映射；</li>
<li>API 版本和路由注册；</li>
<li>WebSocket 连接及消息协议适配。</li>
</ul>
<h3 data-heading="3.2 可以依赖">3.2 可以依赖</h3>
<ul>
<li><code>business</code> 公开的 Use Case、Command、Query 和输入输出 DTO；</li>
<li>FastAPI、Pydantic 等接口框架；</li>
<li>Python 标准库。</li>
</ul>
<h3 data-heading="3.3 不能做什么">3.3 不能做什么</h3>
<ul>
<li>不得直接执行 SQL；</li>
<li>不得直接使用 SQLAlchemy Session；</li>
<li>不得直接调用 Repository 实现；</li>
<li>不得直接调用 LLM、ASR、地图、日历或通知 SDK；</li>
<li>不得编写核心业务规则；</li>
<li>不得决定待办是否允许完成、日程是否允许修改等业务结果；</li>
<li>不得跨模块直接修改数据库；</li>
<li>不得返回 ORM Model；</li>
<li>不得把 FastAPI 的 <code>Request</code>、<code>Depends</code>、<code>HTTPException</code> 传入业务层；</li>
<li>不得在 Router 中自行提交或回滚数据库事务；</li>
<li><code>api/dependencies.py</code> 只能取得 Composition Root 已组装好的 Use Case，不得在其中<br>
创建数据库连接、Repository、Gateway 或其他具体适配器；</li>
<li>不得让其他层反向依赖 <code>api</code>。</li>
</ul>
<h3 data-heading="3.4 正确示例">3.4 正确示例</h3>
<pre><code class="language-python">@router.post("/todos")
def create_todo(
    request: CreateTodoRequest,
    service: CreateTodoUseCase = Depends(get_create_todo_use_case),
) -> TodoResponse:
    result = service.execute(CreateTodoCommand(title=request.title))
    return TodoResponse.from_result(result)
</code></pre>
<h3 data-heading="3.5 错误示例">3.5 错误示例</h3>
<pre><code class="language-python">@router.post("/todos")
def create_todo(request: CreateTodoRequest, session: Session):
    todo = TodoModel(title=request.title)
    session.add(todo)
    session.commit()
    return todo
</code></pre>
<hr>
<h2 data-heading="4. &#x60;business/&#x60;：业务核心层">4. <code>business/</code>：业务核心层</h2>
<h3 data-heading="4.1 负责什么">4.1 负责什么</h3>
<p><code>business</code> 保存稳定的业务规则、业务模型和应用用例。</p>
<p>可以包含：</p>
<ul>
<li>Domain Entity；</li>
<li>Value Object；</li>
<li>Command 和 Command Handler；</li>
<li>Query 和 Query Handler；</li>
<li>Use Case / Application Service；</li>
<li>业务 DTO；</li>
<li>Repository Port；</li>
<li>Query Port；</li>
<li>外部能力 Port；</li>
<li>Domain Event；</li>
<li>业务异常；</li>
<li>权限、状态流转、版本检查、幂等和确认规则。</li>
</ul>
<h3 data-heading="4.2 可以依赖">4.2 可以依赖</h3>
<ul>
<li>Python 标准库；</li>
<li><code>business</code> 内部明确公开的模块。</li>
</ul>
<h3 data-heading="4.3 禁止依赖">4.3 禁止依赖</h3>
<ul>
<li><code>api</code>；</li>
<li><code>data</code>；</li>
<li><code>gateway</code>；</li>
<li><code>infrastructure</code>；</li>
<li><code>intelligence</code>；</li>
<li>FastAPI；</li>
<li>SQLAlchemy；</li>
<li>HTTP 请求响应 Schema；</li>
<li>具体 LLM、ASR、地图、日历或通知 SDK。</li>
</ul>
<h3 data-heading="4.4 不能做什么">4.4 不能做什么</h3>
<ul>
<li>不得读取环境变量；</li>
<li>不得创建数据库连接；</li>
<li>不得处理 HTTP Request/Response；</li>
<li>不得抛出 <code>HTTPException</code>；</li>
<li>不得直接调用外部服务；</li>
<li>不得知道 Repository、LLM 或通知服务的具体实现类；</li>
<li>不得把数据库事务散落在多个业务服务中；</li>
<li>不得绕过 Command 直接修改其他模块拥有的数据。</li>
</ul>
<h3 data-heading="4.5 Port 示例">4.5 Port 示例</h3>
<pre><code class="language-python">from typing import Protocol


class TodoRepository(Protocol):
    def get(self, todo_id: str, user_id: str) -> Todo | None:
        ...

    def save(self, todo: Todo) -> None:
        ...
</code></pre>
<p>业务层只声明“需要什么能力”，不决定该能力使用 PostgreSQL、内存数据库还是第三方服务。</p>
<hr>
<h2 data-heading="5. &#x60;data/&#x60;：数据持久化适配层">5. <code>data/</code>：数据持久化适配层</h2>
<h3 data-heading="5.1 负责什么">5.1 负责什么</h3>
<p><code>data</code> 负责实现 <code>business</code> 声明的持久化 Port。</p>
<p>可以包含：</p>
<ul>
<li>SQLAlchemy ORM Model；</li>
<li>Repository 实现；</li>
<li>Query Port 实现；</li>
<li>Engine 和 Session Factory；</li>
<li>ORM Model 与业务 Entity 的映射；</li>
<li>数据库查询优化；</li>
<li>Unit of Work 实现；</li>
<li>数据库锁和原子事务实现；</li>
<li>Transactional Outbox 的持久化实现。</li>
</ul>
<h3 data-heading="5.2 可以依赖">5.2 可以依赖</h3>
<ul>
<li><code>business</code> 中的 Entity、DTO 和 Port；</li>
<li>SQLAlchemy、数据库驱动；</li>
<li>Python 标准库。</li>
</ul>
<h3 data-heading="5.3 不能做什么">5.3 不能做什么</h3>
<ul>
<li>不得定义业务规则；</li>
<li>不得处理 HTTP 请求；</li>
<li>不得返回 FastAPI Response；</li>
<li>不得调用 LLM、ASR、地图或通知服务；</li>
<li>不得把 ORM Model 当作业务 Entity 对外传递；</li>
<li>不得让调用方取得 Session 后任意修改数据；</li>
<li>不得绕过业务 Command 修改其他模块的数据；</li>
<li>不得在 Repository 中隐藏事务提交；</li>
<li>不得在数据库事务提交前向外部 Broker 或服务发布成功事件；</li>
<li>不得先提交业务数据、再在另一个非原子步骤补写可靠事件。</li>
</ul>
<h3 data-heading="5.4 事务边界">5.4 事务边界</h3>
<pre><code class="language-text">执行 Command
    ↓
读取数据并检查所有权、版本和幂等条件
    ↓
修改业务对象
    ↓
Repository 保存
    ↓
在同一事务中写入需要可靠投递的 Outbox Event
    ↓
提交数据库事务
    ↓
Dispatcher 发布 Outbox Event
</code></pre>
<p>事务失败时，业务数据和 Outbox Event 必须一起回滚。事件发布失败时保留 Outbox<br>
记录并安全重试，不得重复产生业务写入。</p>
<hr>
<h2 data-heading="6. &#x60;gateway/&#x60;：外部服务适配层">6. <code>gateway/</code>：外部服务适配层</h2>
<h3 data-heading="6.1 负责什么">6.1 负责什么</h3>
<p><code>gateway</code> 负责连接 TimeFlow 之外的服务，并实现业务层声明的外部能力 Port。</p>
<p>可以包含：</p>
<ul>
<li>ASR 语音识别客户端；</li>
<li>LLM Provider 客户端；</li>
<li>地图服务客户端；</li>
<li>Push Notification 客户端；</li>
<li>邮件、短信服务客户端；</li>
<li>外部日历客户端；</li>
<li>外部 API 的认证、超时、重试和限流；</li>
<li>外部 DTO 与内部 DTO 的转换；</li>
<li>外部错误的统一转换。</li>
</ul>
<h3 data-heading="6.2 可以依赖">6.2 可以依赖</h3>
<ul>
<li><code>business</code> 声明的 Port 和内部 DTO；</li>
<li>外部服务 SDK；</li>
<li>HTTP Client；</li>
<li>Python 标准库。</li>
</ul>
<h3 data-heading="6.3 不能做什么">6.3 不能做什么</h3>
<ul>
<li>不得直接写业务数据库；</li>
<li>不得直接调用业务 Repository；</li>
<li>不得决定业务状态；</li>
<li>不得自行创建、完成或删除待办；</li>
<li>不得自行创建或修改日程；</li>
<li>不得处理 FastAPI Router；</li>
<li>不得把第三方 SDK 对象返回给业务层；</li>
<li>不得把第三方错误码直接泄漏给业务层；</li>
<li>不得在重试过程中重复执行非幂等业务写入；</li>
<li>不得把第三方返回内容直接视为可信业务事实。</li>
</ul>
<h3 data-heading="6.4 外部结果处理流程">6.4 外部结果处理流程</h3>
<pre><code class="language-text">business 通过 IntentInterpreterPort 请求解释
    ↓
intelligence 通过 LLMProviderPort 请求模型能力
    ↓
gateway 调用外部服务并转换返回值
    ↓
gateway 返回内部 DTO
    ↓
intelligence 校验输出并生成候选 Command
    ↓
business 校验权限、业务规则、版本和幂等条件
    ↓
用户确认
    ↓
business 执行 Command
</code></pre>
<p><code>gateway</code> 只负责“如何调用外部能力”，不负责解释用户意图、生成最终业务决定<br>
或判断“业务上应该做什么”。</p>
<hr>
<h2 data-heading="7. &#x60;intelligence/&#x60;：智能解释与候选生成层">7. <code>intelligence/</code>：智能解释与候选生成层</h2>
<h3 data-heading="7.1 负责什么">7.1 负责什么</h3>
<p><code>intelligence</code> 使用确定性规则或 AI 将自然语言转换为结构化意图和候选操作。</p>
<p>可以包含：</p>
<ul>
<li>用户意图识别；</li>
<li>参数提取；</li>
<li>对话上下文整理；</li>
<li>Prompt 构造；</li>
<li>模型输出解析；</li>
<li>模型输出 Schema 校验；</li>
<li>候选 Command 生成；</li>
<li>不确定信息识别；</li>
<li>追问内容生成；</li>
<li>AI 失败降级策略。</li>
</ul>
<h3 data-heading="7.2 可以依赖">7.2 可以依赖</h3>
<ul>
<li><code>business</code> 中的 DTO、候选类型和 Port；</li>
<li>纯计算、纯解析工具；</li>
<li>Python 标准库。</li>
</ul>
<h3 data-heading="7.3 不能做什么">7.3 不能做什么</h3>
<ul>
<li>不得直接持久化业务数据；</li>
<li>不得直接操作 Repository 或 Session；</li>
<li>不得直接修改日程和待办；</li>
<li>不得绕过用户确认执行写操作；</li>
<li>不得把模型输出当成已验证事实；</li>
<li>不得自行决定提醒用户的最终时机；</li>
<li>不得直接依赖具体 LLM SDK，应通过 Port 调用；</li>
<li>不得吞掉模型解析失败或字段缺失；</li>
<li>不得虚构业务契约中不存在的字段；</li>
<li>不得绕过业务层的权限、版本和幂等检查。</li>
</ul>
<h3 data-heading="7.4 与其他目录的区别">7.4 与其他目录的区别</h3>
<ul>
<li><code>intelligence</code>：解释输入、构造上下文、验证 AI 输出和生成候选；</li>
<li><code>gateway</code>：调用具体的 LLM、ASR 或其他第三方服务；</li>
<li><code>business</code>：判断候选是否符合业务规则；</li>
<li><code>data</code>：在确认和业务校验通过后持久化结果。</li>
</ul>
<hr>
<h2 data-heading="8. &#x60;infrastructure/&#x60;：运行基础设施层">8. <code>infrastructure/</code>：运行基础设施层</h2>
<h3 data-heading="8.1 负责什么">8.1 负责什么</h3>
<p><code>infrastructure</code> 保存与具体业务无关的通用运行能力。</p>
<p>可以包含：</p>
<ul>
<li>环境变量和配置读取；</li>
<li>日志配置；</li>
<li>Trace 和 Metrics；</li>
<li>时间、UUID 等基础实现；</li>
<li>应用启动和关闭辅助设施；</li>
<li>通用序列化配置；</li>
<li>运行环境相关适配。</li>
</ul>
<h3 data-heading="8.2 可以依赖">8.2 可以依赖</h3>
<ul>
<li>Python 标准库和通用运行库；</li>
<li>当实现 <code>ClockPort</code>、<code>IdGeneratorPort</code> 等基础能力时，可以受限依赖<br>
<code>business</code> 中对应的 Port 和基础类型。</li>
</ul>
<h3 data-heading="8.3 不能做什么">8.3 不能做什么</h3>
<ul>
<li>不得保存待办、日程等业务规则；</li>
<li>不得定义 HTTP 接口；</li>
<li>不得成为存放“不知道放哪里代码”的公共目录；</li>
<li>不得编排完整业务用例；</li>
<li>不得主动跨模块修改业务数据；</li>
<li>不得让业务层依赖具体配置读取方式；</li>
<li>除实现基础能力 Port 外，不得依赖 <code>business</code> 的 Entity、Use Case 或业务服务；</li>
<li>不得在模块导入时连接数据库或调用网络；</li>
<li>不得保存某个第三方服务专属的适配代码，该类代码应放入 <code>gateway</code>。</li>
</ul>
<hr>
<h2 data-heading="9. &#x60;main.py&#x60;：应用组装入口">9. <code>main.py</code>：应用组装入口</h2>
<h3 data-heading="9.1 负责什么">9.1 负责什么</h3>
<p><code>main.py</code> 是 Composition Root，负责把各层的具体实现组装为可运行应用。</p>
<p>可以负责：</p>
<ul>
<li>创建 FastAPI Application；</li>
<li>加载 Settings；</li>
<li>创建数据库 Engine 和 Session Factory；</li>
<li>创建 Repository、Gateway 和 Use Case；</li>
<li>将具体实现注入业务 Port；</li>
<li>注册 API Router；</li>
<li>注册启动和关闭生命周期。</li>
</ul>
<h3 data-heading="9.2 不能做什么">9.2 不能做什么</h3>
<ul>
<li>不得编写业务规则；</li>
<li>不得包含具体 SQL；</li>
<li>不得实现 Repository；</li>
<li>不得解析复杂 HTTP 参数；</li>
<li>不得直接处理具体业务请求；</li>
<li>不得成为大型 Service Locator；</li>
<li>不得在模块导入阶段执行不可控的网络连接或业务写入。</li>
</ul>
<hr>
<h2 data-heading="10. 目录依赖矩阵">10. 目录依赖矩阵</h2>
<p><code>允许</code> 表示可以直接依赖；<code>受限</code> 表示只能依赖明确列出的 Port 和基础类型；<br>
<code>禁止</code> 表示不能直接依赖。</p>

调用方 | api | business | data | gateway | intelligence | infrastructure
-- | -- | -- | -- | -- | -- | --
api | 允许 | 允许 | 禁止 | 禁止 | 禁止 | 禁止
business | 禁止 | 允许 | 禁止 | 禁止 | 禁止 | 禁止
data | 禁止 | 允许 | 允许 | 禁止 | 禁止 | 禁止
gateway | 禁止 | 允许 | 禁止 | 允许 | 禁止 | 禁止
intelligence | 禁止 | 允许 | 禁止 | 禁止 | 允许 | 禁止
infrastructure | 禁止 | 受限 | 禁止 | 禁止 | 禁止 | 允许


<p>登记规则：</p>
<ul>
<li>其他模块可以通过 Query Port 读取，不得直接调用该表的 Repository；</li>
<li>其他模块需要修改时，必须调用所有者公开的 Command；</li>
<li><code>data</code> 只实现所有者声明的 Port，不因持有 ORM Model 而拥有业务写入权；</li>
<li>同步映射表、幂等表、Outbox 表也必须标明唯一维护者；</li>
<li>一个事务需要修改多个聚合时，由业务 Use Case 协调各聚合公开的 Command 或<br>
Unit of Work，不得绕过所有者直接更新表。</li>
</ul>
<h2 data-heading="12. 新增代码时的目录判断">12. 新增代码时的目录判断</h2>
<p>新增文件前依次判断：</p>
<ol>
<li>HTTP 请求、响应或协议适配：放入 <code>api</code>。</li>
<li>业务规则、Command、Query、Entity 或 Port：放入 <code>business</code>。</li>
<li>ORM Model、Repository 或 Query Port 实现：放入 <code>data</code>。</li>
<li>第三方服务调用实现：放入 <code>gateway</code>。</li>
<li>自然语言解释、Prompt、AI 输出校验或候选生成：放入 <code>intelligence</code>。</li>
<li>与具体业务无关的配置、日志或运行能力：放入 <code>infrastructure</code>。</li>
<li>各层具体实现的创建和连接：放入 <code>main.py</code> 或单独的 Composition Root。</li>
</ol>
<p>如果一个文件同时承担两种以上职责，应先拆分职责，而不是选择一个目录强行放入。</p>
<hr>
<h2 data-heading="13. Code Review 检查清单">13. Code Review 检查清单</h2>
<p>提交 Backend 代码前至少检查：</p>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><code>business</code> 没有导入 FastAPI、SQLAlchemy 或任何外层目录；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Router 没有直接操作数据库；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><code>api/dependencies.py</code> 没有创建 Repository、Gateway 或数据库连接；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">API Schema 与业务 DTO 没有混用；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">ORM Model 没有泄漏到 <code>data</code> 之外；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">外部 SDK 类型没有泄漏到 <code>gateway</code> 之外；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">AI 输出只生成候选，没有直接写入业务数据；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">AI、语音和自然语言产生的写操作经过权限、用户确认、版本和幂等检查；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">外部同步写入经过授权范围、来源、版本、幂等和冲突检查；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">跨模块读取通过 Query Port；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">跨模块修改通过 Command；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">每张业务表及同步辅助表都有唯一写入所有者；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">可靠事件与业务数据在同一事务中写入 Outbox；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">事务失败时没有发布成功事件，事件重试不会重复业务写入；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">配置和具体实现由 Composition Root 注入；</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">新增依赖符合目录依赖矩阵。</li>
</ul>