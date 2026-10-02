# 可观测性

## 1. 技术栈

| 组件 | 选型 | 位置 |
|---|---|---|
| Trace / Log | `tracing` 0.1 + `tracing-subscriber` 0.3（JSON） | `shared-platform/src/tracing_init.rs`、`json_logging.rs` |
| Trace 导出 | OpenTelemetry SDK 0.24 + OTLP 0.17 | `opentelemetry-otlp` |
| Metrics 采集 | `metrics` + Prometheus | `shared-platform/src/metrics.rs` |
| 指标存储 | Prometheus | `docker/observability/prometheus.yml` |
| 可视化 | Grafana | `docker/observability/grafana/` |
| 采集代理 | OTel Collector | `docker/observability/otel-collector-config.yaml` |

启动可观测性栈：

```bash
docker compose -f docker/observability/docker-observability.yml up -d
```

---

## 2. 结构化日志

日志为 JSON 格式，便于机器解析。字段规范见 `RGS-REQ-008` / `RGS-BAS-004`（埋点与日志规范，新增 ARC-020）。

### 必备字段

| 字段 | 说明 |
|---|---|
| `timestamp` | UTC 时间戳 |
| `level` | 日志级别 |
| `service` | 服务名（域标识） |
| `trace_id` | 链路追踪 ID |
| `span_id` | 当前 span ID |
| `message` | 日志正文 |
| `player_id` | 涉及玩家时填写（脱敏后） |

### 脱敏

日志中的敏感信息必须脱敏：账号标识按规则截断或哈希，密钥与口令**一律不记录**。

脱敏实现见 `shared-platform`。新增日志字段时需同步评估是否引入敏感信息。

### trace_id 传播

跨域调用必须携带 `trace_id`，传播规范见 `RGS-SPEC-CROSS-006_日志trace_id传播规范`。

实现层面由 `shared-platform/src/grpc_tracing.rs`（gRPC 拦截器）与 `span_helpers.rs` 承担——**业务代码不应手工传递 trace_id**，拦截器自动完成提取与注入。

---

## 3. 指标

### 内置指标

| 指标域 | 说明 |
|---|---|
| 服务基础 | 请求数、错误数、延迟分位数（P50 / P95 / P99） |
| gRPC | 按方法划分的调用统计、状态码分布 |
| 数据库 | 连接池使用率、查询延迟、事务回滚数 |
| Outbox | 积压量、投递延迟、投递失败数（`outbox_metrics_reporter.rs`） |
| 控制面 | 集群节点状态、PFAU 阶段（`cluster-ops/src/metrics.rs`） |
| 运维负荷 | OLU 预算消耗（`cluster-ops/src/realm_lifecycle/olu_reporter.rs`） |

指标端点由 `shared-platform/src/metrics_endpoint.rs` 暴露。

### 服务总览看板

`grafana/dashboards/rgs-services-overview.json` —— 各服务的请求量、错误率、延迟。

---

## 4. Outbox 看板

`grafana/dashboards/rgs-outbox-overview.json` —— Outbox 积压与投递延迟。

**这个看板是异步链路健康度的第一指标**：Outbox 积压持续增长意味着事件正在积压，依赖事件的业务最终会出现数据不一致。

### 告警规则

`prometheus-rules/rgs-outbox-alerts.yaml` 定义 Outbox 相关告警。

建议关注的告警：

| 告警 | 含义 |
|---|---|
| Outbox 积压持续增长 | 事件投递跟不上，或 relay 故障 |
| Outbox 投递失败率上升 | 下游不可用或消息格式问题 |
| DLQ 出现新消息 | 消费端系统性失败 |

---

## 5. 健康检查

每个域服务：

1. 实现 `HealthCheck` RPC
2. 注册 `grpc.health.v1.Health` 标准服务（`tonic-health` 0.12）
3. K8s 探针使用 `grpc_health_probe` 在 mTLS 下探测

> 不用 TCP 端口探测：端口通不代表服务健康。gRPC 健康探测能发现"进程活着但依赖不可用"的情况。

---

## 6. 采样

高频路径（tick 循环、批量查询）启用采样，避免可观测性成本超过业务成本。

采样率配置见 `RGS-BAS-004`；`trace_sample_ratio` 的最终数值留待详细设计阶段确认。

**采样不应关闭错误路径的 trace** —— 失败请求的 trace 是排查问题的关键，不采样。

---

## 7. 排障路径

排查线上问题时按此顺序取证：

1. **Grafana 服务总览** → 哪个服务的错误率或延迟异常
2. **Prometheus 指标** → 是请求侧问题还是依赖侧（DB / NATS）问题
3. **Outbox 看板** → 异步链路是否积压
4. **按 trace_id 查日志** → 单个请求的完整链路
5. **DLQ 检查** → 是否有消息在系统性失败

跨域问题优先看 trace 链路（gRPC 拦截器保证 trace_id 贯穿），不要逐服务翻日志。

---

## 8. 环境差异

| 环境 | 可观测性 |
|---|---|
| 本地 dev | 可选，`docker compose -f docker/observability/` |
| k3s 集成 | 完整栈，OTel Collector 采集全部域 |
| 生产 | 完整栈 + 告警接入 + 日志聚合后端 |

日志聚合后端选型（TBD-INF-002 类问题）与 BI 工具部署配置留待后续确认。
