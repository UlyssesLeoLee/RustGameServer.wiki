# 平台层

平台层提供跨域公共能力，**不承载业务逻辑**。三个核心 crate：`shared-platform`、`cluster-ops`、`function-plane`。

---

## 1. shared-platform

`crates/shared-platform` 是所有域共享的基础库。

### 模块构成

| 模块 | 职责 |
|---|---|
| `client.rs` | gRPC 客户端工厂（统一 mTLS 配置、连接复用） |
| `tls.rs` | TLS / mTLS 配置装载 |
| `cert_rotation.rs` | 证书轮换（运行时热加载，无需重启） |
| `messaging.rs` / `producer.rs` / `consumer.rs` | NATS 消息生产与消费 |
| `outbox.rs` / `outbox_relay.rs` / `outbox_metrics_reporter.rs` | Outbox 写入、relay 投递、投递指标 |
| `dlq.rs` | 死信队列 |
| `retry.rs` | 重试策略 |
| `rbac.rs` | RBAC 原语 |
| `grpc_tracing.rs` / `span_helpers.rs` | gRPC 拦截器与 span 辅助 |
| `tracing_init.rs` / `json_logging.rs` | tracing 初始化与 JSON 结构化日志 |
| `metrics.rs` / `metrics_endpoint.rs` | 指标注册与暴露端点 |
| `subject.rs` | 事件主题（subject）命名规范 |
| `data_driven.rs` | 数据驱动配置 |
| `channel.rs` | 通道抽象 |
| `proto.rs` | `common.proto` 生成代码 |

### 公共契约

跨域公共消息类型集中在 `proto/common/v1/common.proto`。域内专有类型**不得**放入 common——common 是共享面，每加一个类型都在扩大所有域的耦合。

### rustls 加密提供者

`rustls` 0.23 默认 features 不带 crypto provider，必须显式选择 `ring` 或 `aws-lc-rs`。本项目选 `ring`，并在 `rgs-testkit` 加载时通过 `#[ctor::ctor]` 自动 `install_default()`。

若缺少这一步，测试会以 panic 形式失败在 `CryptoProvider::install_default required`（rustls-0.23.43 `src/crypto/mod.rs:249`）。

---

## 2. cluster-ops —— 集群运营控制面

`crates/cluster-ops` 是独立进程（持 `cluster_ops_db`），核心是 **realm 生命周期编排**（realm = 集群分片/租户单元）。

```
src/
├── main.rs / lib.rs / db.rs / entity.rs / error.rs / proto.rs / repository.rs / service.rs
└── realm_lifecycle/
    ├── service.rs            # 生命周期 gRPC 服务
    ├── operators.rs          # 管控操作执行
    ├── state.rs              # 生命周期状态机
    ├── feature_adapter.rs    # 每功能原子升级（PFAU）适配
    ├── olu_reporter.rs       # OLU 运维负荷预算上报
    ├── metrics.rs            # 控制面指标
    ├── plans/                # 变更计划（先算后执行）
    │   ├── new_realm_plan / retire_plan / scale_plan / split_plan
    │   ├── merge_plan / archive_plan
    │   ├── archive_policy            # 归档策略
    │   ├── merge_conflict_rule_set_v2 # 合并冲突规则集
    │   └── realm_lifecycle_run       # 一次生命周期运行
    ├── operations/           # 计划的实际执行
    │   └── new_realm / retire / scale / split / merge / archive
    └── tests/
        ├── ut_saga.rs            # 生命周期 Saga
        └── ut_state_machine.rs   # 状态机
```

### plans / operations 分离

这是本域的关键设计：**先算（plan）后执行（operations）**。

| 阶段 | 产出 | 可否回退 |
|---|---|---|
| `plans/` | 完整变更计划 + 冲突规则判定 + 归档策略 | 可 —— 执行前不触碰数据 |
| `operations/` | 实际执行动作 | 不可 —— 需靠 Saga 补偿 |

对 `scale` / `split` / `merge` 这类不可逆操作，先产出可审阅的计划再执行，避免把"做了一半"的集群状态写进数据库。

`merge_conflict_rule_set_v2` 与 `archive_policy` 把冲突判定与归档判定从执行逻辑中抽出，作为可版本化、可回归的规则集。

### 契约

`proto/cluster_ops/v1/cluster_ops.proto`：

| RPC | 说明 |
|---|---|
| `GetNode` | 查询节点 |
| `GetPFAUPhase` | 查询每功能原子升级阶段 |
| `HealthCheck` | 健康检查 |

### 容错哲学

ClusterOpsService 采用 **Active-Active** 部署，配合 **all-reachable** 的 PFAU 容错策略（ADR-0052）：升级过程中任一控制面实例不可达都不阻断升级流程，由剩余实例继续推进。

### 中心事件管理

中心事件管理与每功能原子升级的架构决定见 ADR-0051。

---

## 3. function-plane —— WASM 插件宿主

`crates/function-plane` 承载活动与临时玩法的动态扩展。

| 模块 | 职责 |
|---|---|
| `wasm_host.rs` | Wasmtime 宿主：加载、实例化、fuel 计量 |
| `registry.rs` | 插件注册表（加载、启停、版本） |
| `gateway.rs` | 宿主与插件之间的调用网关 |
| `contract.rs` | 插件合约校验（宿主 API 面、版本兼容） |
| `error.rs` | 错误类型 |

测试共 6 个文件：`tests/ut.rs`（主单元测试）、`tests/ut_coc_policy_wasm.rs`（策略校验）、`tests/ut_wasm_host_extra.rs`（宿主）、`tests/ut_registry_extra.rs`（注册表）、`tests/ut_proptest.rs`（属性测试）、`tests/it_gateway_lifecycle.rs`（网关生命周期集成测试）。

详见 [Plugin Function Plane](Plugin-Function-Plane)。

---

## 4. 平台层使用约定

1. 域**依赖**平台层，平台层**不依赖**任何域
2. 新增公共能力前先确认不是某个域的私有逻辑——放错位置的公共函数比重复代码更贵
3. 平台层的变更影响所有域，需在验证阶梯上跑 L1.2（见 [Testing](Testing)）
4. 平台层不得包含业务规则；出现"if 活动类型 == X"这类判断说明分层被破坏
