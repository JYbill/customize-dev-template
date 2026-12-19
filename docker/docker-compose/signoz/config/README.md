# SigNoz 看板与日志关联模板

三类文件分别用于看板、中心日志处理和主机采集。Docker Compose 不会自动加载本目录。看板和 Pipeline 按 SigNoz v0.156.0 核对，主机采集器用 OpenTelemetry Collector Contrib 0.167.0 验收。上级 Compose 当前指定 SigNoz v0.155.0，跨版本复用时先在目标版本试导入。

## 看板模板

从 [Dashboards → New dashboard → Import JSON](https://signoz.io/docs/dashboards/import-dashboard/) 逐个导入，或使用 `POST /api/v2/dashboards` 创建。每个文件都是完整请求体，V2 是接口版本，`schemaVersion: v6` 是看板结构版本。同名看板已存在时，更改副本的顶层 `name` 和 `spec.display.name`，避免覆盖原看板。

| 文件 | 面板 | 核对内容 |
| --- | ---: | --- |
| [HTTP](dashboards/http.json) | 6 | QPS、5xx、响应耗时、访问量与慢接口排行、未匹配请求 |
| [进程运行时](dashboards/runtime.json) | 11 | 实例表、CPU、RSS、V8、GC 和事件循环 |
| [数据库与 RPC](dashboards/database-rpc.json) | 10 | MariaDB 连接池、Prisma、Redis、BullMQ、RPC |

模板取自 `agent-server/docs/spec/otel/signoz/`，含 Prisma 的 `span.name` 查询修正。默认看最近 30 分钟，每分钟刷新。导入后选实际部署环境和实例，至少等两个采集周期再判断 CPU 是否缺数。RSS 原值为字节，单位选 Bytes (B)。

迁移到其他服务时，检查以下配置。

- 将标签及查询里的 `agent-server` 改为实际的 OTel 服务名。Docker 容器名、PM2 进程名和服务名可以不同。
- 按实际埋点改 `rag.process.role`、`rag.process.memory`、`rag.v8.*` 和 `rag.bullmq.wait.duration.bucket`。仅改服务名不会改变自定义指标前缀。
- `$environment` 默认全选。按部署调整 `$process_role`（api-worker）、`$mysql_pool`（wzj）、`$v8_space`（old_space）。进程重启后按完整实例 ID 区分同一 PID。
- Prisma 和 Redis 使用采样后的 Span。目标服务没有对应埋点时移除或改写面板，不能把无数据当作零调用。

## 中心日志 Pipeline

[app-log-trace.json](logs-pipelines/app-log-trace.json) 来自 224 工作区已部署的第 3 版规则，已移除实例 ID、创建人和时间等元数据。每个工作区只需配置一次。它处理正文含 `[traceId=` 的文本日志，提取 32 位十六进制 Trace ID 和可选的 16 位 Span ID。Trace Parser 写入原生字段后删除两项临时属性。无 ID 的日志原样通过。查询优先用 `log.trace_id` 和 `log.span_id`。

**保存 Pipeline 会更新整个列表。已有规则时不要直接提交模板。** 先用 `GET /api/v1/logs/pipelines/latest` 保存完整响应为工作区外的 `before.json`，检查是否已有同名或同功能规则。以下命令在本目录生成待审请求，保留其他规则及顺序。同名时只替换这一条，不重排已有规则。执行前将示例目录替换为实际的私有备份目录。

```sh
work=/path/to/private-backup
jq -e --slurpfile tpl logs-pipelines/app-log-trace.json '
  select(.status == "success" and (.data.pipelines | type == "array"))
  | .data.pipelines as $old | $tpl[0].pipelines[0] as $new
  | {pipelines: (if any($old[]; .name == $new.name)
      then $old | map(if .name == $new.name then $new else . end)
      else $old + [$new] end
    | to_entries | map(.value + {orderId: (.key + 1)}))}
' "$work/before.json" > "$work/candidate.json"
```

用 `POST /api/v1/logs/pipelines/preview` 预览，向待审请求添加顶层 `logs` 样本数组。覆盖完整 ID、只有 Trace ID、无 ID 和非法 ID。确认旧规则不受影响，写入前再次比对远端版本。确认后将不含样本的 `candidate.json` 发往 `POST /api/v1/logs/pipelines`。回读版本和 `deployStatus`，等待 `deployed`。回退时保留其他人的后续变更，仅恢复本次调整的规则。凭据、实例备份和真实日志不要提交到模板仓库。

## 主机端多行合并

[docker-log-receivers.yaml](collector/docker-log-receivers.yaml) 是主机端配置片段。仅适用于使用 Docker 自动发现和 json-file 日志的 signoz-agent。先备份主机的 agent.yaml 和 Compose 文件，将片段合入 `receivers.receiver_creator.receivers`，替换原有同名项，保留其他接收器和管道。

| 接收器 | Docker 容器名 | 首行识别 |
| --- | --- | --- |
| filelog/nest | agent | NestJS 前缀，支持 ANSI 颜色码，另识别 PM2 启动行和 Node 警告 |
| filelog/wzj | wzj-nodejs-v2 | PID 前缀，可带 PM2 时间 |
| filelog/docker | 除以上两者外的容器 | 维持逐条解析 |

按实际容器名同时修改专用规则和通用规则的排除条件，每个文件只能被一个接收器读取。扩展到其他 NestJS 服务前先检查 stdout 和 stderr 样本。按文件和输出流分别合并，保留原始时间和换行。每次最多 256 行、256 KiB，强制刷新周期 2 秒。没有首行标记的独立输出可能并入上一条，同一流里交错打印的异常也可能混合。

先用目标版本的 Collector 校验合并后的完整配置。只重启 signoz-agent，检查健康状态和监听器数量。此配置从文件末尾开始读取，重启窗口可能漏采。回退时恢复原配置并重启采集器。

## 验收范围

2026-12-19 在 234 发送未登录请求，224 查询确认 Agent 的 21 行异常保存在一条日志中，访问日志独立，两条都指向同一个 HTTP Span。WZJ 的 17 行异常也保持一条，告警和访问日志分别保留。Agent 的日志服务名为 `agent`，Trace 服务名为 `agent-server`，跨信号核对时以原生 ID 为准。

三份看板已通过 v0.156.0 导入转换、请求结构、布局引用和变量检查。尚未在新实例实际导入并重新导出。Pipeline 模板通过了 224 的预览检查。迁移后用新请求验证，历史日志不会重写。
