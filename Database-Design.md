<!-- obsidian --><h1 data-heading="TimeFlow MVP 数据库设计">TimeFlow MVP 数据库设计</h1>
<blockquote>
<p>文档版本：v2.0<br>
文档状态：<code>Draft / Wiki 对齐稿</code><br>
更新日期：2026-07-29<br>
范围：一张 <code>schedules</code> 表；Wiki 字段 + 系统日历日程 ID + 系统闹钟 ID  </p>
</blockquote>
<h2 data-heading="1. 设计结论">1. 设计结论</h2>
<ol>
<li>MVP 只保留一张表：<code>schedules</code>。</li>
<li>日程本体、状态、地点、时间提醒和地理围栏状态都保存在该表。</li>
<li>业务字段以 Wiki §5.2 为准，不增加独立待办、提醒、音频任务或幂等表。</li>
<li>在 Wiki 字段基础上只增加：
<ul>
<li><code>system_schedule_ref_id</code>：系统日历日程 ID。</li>
<li><code>system_alarm_ref_id</code>：系统闹钟 ID。</li>
</ul>
</li>
<li>两个系统 ID 只保存关联值，不保存系统日历或闹钟对象内容。</li>
</ol>
<hr>
<h2 data-heading="2. &#x60;schedules&#x60;">2. <code>schedules</code></h2>
<h3 data-heading="2.1 用途">2.1 用途</h3>
<ul>
<li>存储日程本体。</li>
<li>存储日程状态。</li>
<li>存储时间、地点与提醒字段。</li>
<li>存储地理围栏布防状态。</li>
<li>关联客户端创建的系统日历日程和系统闹钟。</li>
</ul>
<h3 data-heading="2.2 字段">2.2 字段</h3>

字段 | 类型 | 必填 | 说明
-- | -- | -- | --
id | text | 是 | 主键，TimeFlow 日程 ID
user_id | text | 是 | 用户 ID；MVP 默认 default_user
source_mode | text | 是 | manual / voice
schedule_type | text | 是 | time / location
status | text | 是 | scheduled / done / deleted
title | text | 是 | 日程标题
notes | text | 否 | 备注
start_time | text | 否 | ISO-8601 开始时间
end_time | text | 否 | ISO-8601 结束时间
timezone | text | 否 | IANA 时区
location_name | text | 否 | 地点名称
location_address | text | 否 | 地点地址
latitude | real | 否 | 纬度
longitude | real | 否 | 经度
geofence_radius_meters | integer | 是 | 地理围栏半径，默认 100
geofence_armed | integer | 是 | 0/1；地理围栏是否已布防
time_remind_offset_minutes | integer | 是 | 提前提醒分钟数，默认 15
time_triggered_at | text | 否 | 时间提醒首次触发时间
geo_triggered_at | text | 否 | 地点提醒首次触发时间
system_schedule_ref_id | text | 否 | 系统日历日程 ID
system_alarm_ref_id | text | 否 | 系统闹钟 ID
created_at | text | 是 | ISO-8601 创建时间
updated_at | text | 是 | ISO-8601 更新时间


<h3 data-heading="2.3 DDL">2.3 DDL</h3>
<pre><code class="language-sql">CREATE TABLE schedules (
    id text PRIMARY KEY,
    user_id text NOT NULL DEFAULT 'default_user',
    source_mode text NOT NULL,
    schedule_type text NOT NULL,
    status text NOT NULL DEFAULT 'scheduled',
    title text NOT NULL,
    notes text,
    start_time text,
    end_time text,
    timezone text,
    location_name text,
    location_address text,
    latitude real,
    longitude real,
    geofence_radius_meters integer NOT NULL DEFAULT 100,
    geofence_armed integer NOT NULL DEFAULT 1,
    time_remind_offset_minutes integer NOT NULL DEFAULT 15,
    time_triggered_at text,
    geo_triggered_at text,
    system_schedule_ref_id text,
    system_alarm_ref_id text,
    created_at text NOT NULL,
    updated_at text NOT NULL,

    CONSTRAINT schedules_source_mode_ck
        CHECK (source_mode IN ('manual', 'voice')),
    CONSTRAINT schedules_type_ck
        CHECK (schedule_type IN ('time', 'location')),
    CONSTRAINT schedules_status_ck
        CHECK (status IN ('scheduled', 'done', 'deleted')),
    CONSTRAINT schedules_title_ck
        CHECK (length(trim(title)) > 0),
    CONSTRAINT schedules_coordinate_pair_ck
        CHECK ((latitude IS NULL) = (longitude IS NULL)),
    CONSTRAINT schedules_latitude_ck
        CHECK (latitude IS NULL OR latitude BETWEEN -90 AND 90),
    CONSTRAINT schedules_longitude_ck
        CHECK (longitude IS NULL OR longitude BETWEEN -180 AND 180),
    CONSTRAINT schedules_minimum_trigger_ck
        CHECK (
            start_time IS NOT NULL
            OR (latitude IS NOT NULL AND longitude IS NOT NULL)
        ),
    CONSTRAINT schedules_time_type_ck
        CHECK (schedule_type &#x3C;> 'time' OR start_time IS NOT NULL),
    CONSTRAINT schedules_location_type_ck
        CHECK (
            schedule_type &#x3C;> 'location'
            OR (latitude IS NOT NULL AND longitude IS NOT NULL)
        ),
    CONSTRAINT schedules_geofence_radius_ck
        CHECK (geofence_radius_meters > 0),
    CONSTRAINT schedules_geofence_armed_ck
        CHECK (geofence_armed IN (0, 1)),
    CONSTRAINT schedules_remind_offset_ck
        CHECK (time_remind_offset_minutes >= 0)
);

CREATE INDEX schedules_user_status_start_idx
    ON schedules (user_id, status, start_time);

CREATE UNIQUE INDEX schedules_system_schedule_ref_uq
    ON schedules (user_id, system_schedule_ref_id)
    WHERE system_schedule_ref_id IS NOT NULL;

CREATE UNIQUE INDEX schedules_system_alarm_ref_uq
    ON schedules (user_id, system_alarm_ref_id)
    WHERE system_alarm_ref_id IS NOT NULL;
</code></pre>
<hr>
<h2 data-heading="3. 字段规则">3. 字段规则</h2>
<h3 data-heading="3.1 日程">3.1 日程</h3>
<ul>
<li><code>status</code> 只表达日程状态，不表达监听中、已触发或已过期。</li>
<li><code>start_time</code> 和经纬度不能同时为空。</li>
<li><code>schedule_type=time</code> 时必须有 <code>start_time</code>。</li>
<li><code>schedule_type=location</code> 时必须同时有 <code>latitude</code> 和 <code>longitude</code>。</li>
<li>时间和地点可以同时存在；此时 <code>schedule_type=time</code>。</li>
<li><code>end_time</code> 不得早于 <code>start_time</code>，由业务层按时间语义校验。</li>
<li>冲突检测结果只通过接口返回，不写入数据库。</li>
</ul>
<h3 data-heading="3.2 系统日历与闹钟 ID">3.2 系统日历与闹钟 ID</h3>
<ul>
<li>创建 Schedule 时两个字段可以为空。</li>
<li>客户端成功创建系统日历日程后，写入 <code>system_schedule_ref_id</code>。</li>
<li>客户端成功创建系统闹钟后，写入 <code>system_alarm_ref_id</code>。</li>
<li>更新系统日历或闹钟后，用新的 ID 替换旧值。</li>
<li>系统日历或闹钟删除成功后，将对应字段清空为 null。</li>
<li>客户端根据这两个 ID 查询系统对象是否仍存在，并把检查结果回传服务端。</li>
<li>ID 只是系统对象关联值，不直接表示用户是否删除，也不单独决定 <code>status</code>。</li>
</ul>
<h3 data-heading="3.3 地理围栏与触发">3.3 地理围栏与触发</h3>
<ul>
<li><code>geofence_armed=0</code> 用于避免用户在目标地点创建日程后立即触发。</li>
<li>用户离开目标围栏后可以重新设置为 <code>1</code>。</li>
<li><code>time_triggered_at</code> 和 <code>geo_triggered_at</code> 分别记录两种提醒的首次触发时间。</li>
<li>最近位置只在会话或内存中使用，不写入数据库。</li>
</ul>
<h3 data-heading="3.4 状态流转">3.4 状态流转</h3>
<pre><code class="language-text">scheduled → done
scheduled → deleted
done → deleted
</code></pre>
<ul>
<li><code>done</code> 和 <code>deleted</code> 不恢复为 <code>scheduled</code>。</li>
<li>删除系统日历或闹钟对象不等于删除 TimeFlow 日程。</li>
</ul>
<hr>
<h2 data-heading="4. 已有表增量迁移">4. 已有表增量迁移</h2>
<p>如果 <code>schedules</code> 已存在，只增加两个字段和对应索引：</p>
<pre><code class="language-sql">ALTER TABLE schedules
    ADD COLUMN IF NOT EXISTS system_schedule_ref_id text,
    ADD COLUMN IF NOT EXISTS system_alarm_ref_id text;

CREATE UNIQUE INDEX IF NOT EXISTS schedules_system_schedule_ref_uq
    ON schedules (user_id, system_schedule_ref_id)
    WHERE system_schedule_ref_id IS NOT NULL;

CREATE UNIQUE INDEX IF NOT EXISTS schedules_system_alarm_ref_uq
    ON schedules (user_id, system_alarm_ref_id)
    WHERE system_alarm_ref_id IS NOT NULL;
</code></pre>
<p>创建唯一索引前必须先检查重复系统 ID；发现重复时停止迁移并人工确认映射。</p>
<hr>