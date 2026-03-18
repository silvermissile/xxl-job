---
name: xxl-job-admin
description: 操作 XXL-JOB 调度中心：查询/创建/启停/触发任务，查看执行日志，管理执行器组。结合数据库 MCP 工具和 HTTP API 两种方式。当用户提到 xxl-job、调度任务、定时任务、执行器、触发任务时使用此技能。
---

# XXL-JOB Admin 操作技能

通过 **数据库 MCP 工具 + HTTP API** 操作 XXL-JOB 调度中心。查询优先用 SQL，触发/启停/写操作必须用 API。

## 环境配置

从 Shell 环境变量读取，未设置则用默认值：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `XXLJOB_ADMIN_URL` | `http://192.168.16.16:31868/xxl-job-admin` | Admin 地址 |
| `XXLJOB_USERNAME` | `ai_cursor` | 登录用户名 |
| `XXLJOB_PASSWORD` | `ai_test_123` | 登录密码 |
| `XXLJOB_COOKIE_FILE` | `/tmp/xxljob_cookie.txt` | Cookie 文件路径 |

每次 curl 调用前初始化变量：

```bash
XXLJOB_URL="${XXLJOB_ADMIN_URL:-http://192.168.16.16:31868/xxl-job-admin}"
XXLJOB_USER="${XXLJOB_USERNAME:-ai_cursor}"
XXLJOB_PASS="${XXLJOB_PASSWORD:-ai_test_123}"
XXLJOB_COOKIE="${XXLJOB_COOKIE_FILE:-/tmp/xxljob_cookie.txt}"
```

## 操作模式选择

| 操作类型 | 方式 | 原因 |
|---|---|---|
| 查询任务/日志/统计 | SQL (execute_xxljob_sql) | 快速灵活 |
| **触发任务** | **HTTP API** | SQL 无法触发调度引擎 |
| **启动/停止任务** | **HTTP API** | 涉及调度状态变更 |
| **创建/修改/删除任务** | **HTTP API** | 需要业务校验 |

## 一、HTTP API 操作

### 1.1 登录

如请求返回 HTML 或非 200，需重新登录。Cookie 有效期 7 天。

```bash
curl -s -c "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/auth/doLogin" \
  -d "userName=${XXLJOB_USER}&password=${XXLJOB_PASS}&ifRemember=on"
```

成功返回: `{"code":200,"msg":"成功"}`

### 1.2 手动触发任务

```bash
curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/trigger" \
  -d "id={任务ID}&executorParam={参数,需URL编码}&addressList="
```

### 1.3 启动/停止任务

```bash
curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/start" \
  -d "ids[]={任务ID}"

curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/stop" \
  -d "ids[]={任务ID}"
```

### 1.4 创建任务

```bash
curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/insert" \
  -d "jobGroup={执行器组ID}" \
  -d "jobDesc={描述}" \
  -d "author={作者}" \
  -d "scheduleType={NONE|CRON|FIX_RATE}" \
  -d "scheduleConf={Cron表达式或秒数}" \
  -d "glueType={BEAN|GLUE_SHELL|GLUE_PYTHON|...}" \
  -d "executorHandler={Handler名,BEAN模式需要}" \
  -d "executorRouteStrategy=FIRST" \
  -d "misfireStrategy=DO_NOTHING" \
  -d "executorBlockStrategy=SERIAL_EXECUTION" \
  -d "executorTimeout=0" \
  -d "executorFailRetryCount=0"
```

### 1.5 修改任务

同创建，额外加 `id={任务ID}`：

```bash
curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/update" \
  -d "id={任务ID}&jobGroup={组ID}&jobDesc={描述}&..."
```

### 1.6 删除任务

```bash
curl -s -b "$XXLJOB_COOKIE" -X POST "${XXLJOB_URL}/jobinfo/delete" \
  -d "ids[]={任务ID}"
```

### 1.7 查询任务列表 (API)

```bash
curl -s -b "$XXLJOB_COOKIE" \
  "${XXLJOB_URL}/jobinfo/pageList?offset=0&pagesize=20&jobGroup=0&triggerStatus=-1&jobDesc=&executorHandler=&author="
```

`jobGroup`: 0=全部 | `triggerStatus`: -1=全部, 0=停止, 1=运行

### 1.8 查询日志 (API)

```bash
curl -s -b "$XXLJOB_COOKIE" \
  "${XXLJOB_URL}/joblog/pageList?offset=0&pagesize=10&jobGroup={组ID}&jobId={任务ID}&logStatus=-1&filterTime="
```

`jobId` 必须大于 0 | `logStatus`: -1=全部, 1=成功, 2=失败, 3=进行中
`filterTime` 格式: `yyyy-MM-dd HH:mm:ss - yyyy-MM-dd HH:mm:ss`

### 1.9 查询执行器组 (API)

```bash
curl -s -b "$XXLJOB_COOKIE" \
  "${XXLJOB_URL}/jobgroup/pageList?offset=0&pagesize=10&appname=&title="
```

## 二、数据库 SQL 查询 (execute_xxljob_sql)

### 查询所有任务及状态

```sql
SELECT i.id, g.title AS group_name, i.job_desc, i.executor_handler,
       i.schedule_type, i.schedule_conf,
       CASE i.trigger_status WHEN 0 THEN '停止' WHEN 1 THEN '运行' END AS status,
       i.glue_type, i.author
FROM xxl_job_info i LEFT JOIN xxl_job_group g ON i.job_group = g.id
ORDER BY i.id
```

### 查询最近执行日志

```sql
SELECT l.id, l.job_id, i.job_desc, l.executor_address,
       l.trigger_time, l.handle_time,
       CASE l.handle_code WHEN 200 THEN '成功' WHEN 0 THEN '进行中' ELSE '失败' END AS status,
       l.handle_msg
FROM xxl_job_log l LEFT JOIN xxl_job_info i ON l.job_id = i.id
ORDER BY l.trigger_time DESC LIMIT 20
```

### 查询失败记录

```sql
SELECT l.id, l.job_id, i.job_desc, l.trigger_time, l.handle_code, l.handle_msg
FROM xxl_job_log l LEFT JOIN xxl_job_info i ON l.job_id = i.id
WHERE l.handle_code NOT IN (0, 200)
ORDER BY l.trigger_time DESC LIMIT 20
```

### 调度统计报表 (近7天)

```sql
SELECT trigger_day, running_count, suc_count, fail_count,
       (suc_count + fail_count + running_count) AS total
FROM xxl_job_log_report ORDER BY trigger_day DESC LIMIT 7
```

### 执行器组列表

```sql
SELECT id, app_name, title, address_type, address_list,
       CASE address_type WHEN 0 THEN '自动注册' WHEN 1 THEN '手动录入' END AS type_text
FROM xxl_job_group ORDER BY id
```

### 在线执行器

```sql
SELECT registry_key AS app_name, registry_value AS address, update_time
FROM xxl_job_registry WHERE registry_group = 'EXECUTOR'
ORDER BY update_time DESC
```

### 任务 GLUE 代码

```sql
SELECT id, job_desc, glue_type, glue_source FROM xxl_job_info WHERE id = {任务ID}
```

## 三、注意事项

1. **触发必须走 API**: `JobTrigger.trigger()` 涉及执行器路由 + Netty 远程调用，SQL 无法实现
2. **Cookie 过期**: curl 返回 HTML (含 `<title>Error</title>`) 时需重新登录
3. **参数编码**: JSON 等特殊字符用 `--data-urlencode` 处理
4. **日志 API**: `jobId` 必须 > 0，跨任务查询用 SQL
5. **SQL 只读**: 仅使用 SELECT，禁止 UPDATE/DELETE

## 四、表结构与枚举速查

**核心表**: `xxl_job_info`(任务), `xxl_job_group`(执行器组), `xxl_job_log`(日志), `xxl_job_log_report`(报表), `xxl_job_registry`(注册), `xxl_job_user`(用户)

**调度类型**: `NONE`, `CRON`, `FIX_RATE`
**GLUE类型**: `BEAN`, `GLUE_GROOVY`, `GLUE_SHELL`, `GLUE_PYTHON`, `GLUE_PHP`, `GLUE_NODEJS`, `GLUE_POWERSHELL`
**路由策略**: `FIRST`, `LAST`, `ROUND`, `RANDOM`, `CONSISTENT_HASH`, `LEAST_FREQUENTLY_USED`, `LEAST_RECENTLY_USED`, `FAILOVER`, `BUSYOVER`, `SHARDING_BROADCAST`
**触发状态**: 0=停止, 1=运行
**执行码**: 200=成功, 500=失败, 0=进行中
