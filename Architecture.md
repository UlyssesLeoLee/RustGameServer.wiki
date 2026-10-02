# 总体架构

## 1. 架构风格

RGS 采用**限界上下文（DDD Bounded Context）**驱动的分布式单体演进架构：

- 每个业务域是独立的 **Atomic App**：独立进程 + 独立数据库 + 独立 gRPC 契约 + 独立部署单元
- 域之间**不共享数据库**，不跨库直连，只能通过 gRPC 调用或事件通信
- 平台层提供跨域公共能力（messaging / outbox / TLS / metrics / RBAC），但**不承载业务逻辑**
- 工具 crate 提供测试、证书签发、运维上报等非业务能力

这一设计对应需求体系中的 **ARC-008（六域独立数据库原则）**，也是后续容量规划（ARC-040 横向分片）与功能挂载（ARC-018）能够独立演进的前提。

---

## 2. 分层视图

```
                        ┌─────────────────────────────┐
                        │       客户端 / SDK          │
                        │  Bevy · Unity · UE 薄适配层   │
                        └──────────────┬──────────────┘
                                       │ gRPC (mTLS)
                        ┌──────────────▼──────────────┐
   ┌────────────┐       │      network-gateway        │  接入层
   │ gm-backend │       └──────────────┬──────────────┘
   │  (GM 控制台)│                      │
   └──────┬─────┘       ┌──────────────▼──────────────┐
          │             │   业务域层 (6 域 + 扩展域)   │
          │             │  player  economy  match     │
          │             │  social   admin   batch     │
          │             │  scene  battle  card guild  │
          │             │  activity  replay  i18n ...  │
          │             └──────────────┬──────────────┘
          │                            │
          │             ┌──────────────▼──────────────┐
          │             │       平台层 (Platform)      │
          │             │  shared-platform            │
          │             │  cluster-ops                │
          │             │  function-plane (WASM 宿主)  │
          │             └──────────────┬──────────────┘
          │                            │
   ┌──────▼────────────────────────────▼──────────────┐
   │  基础设施                                          │
   │  PostgreSQL ×6   NATS   Valkey   OTel Collector  │
   │  Prometheus   Grafana   k3s / docker compose      │
   └───────────────────────────────────────────────────┘
```

---

## 3. 域划分

### 3.1 核心 6 域

| 域 | crate | 数据库 | 端口 | 核心职责 |
|---|---|---|---|---|
| player | `player-service` | `player_db` | 50051 | 账号、角色、卡组、资产查询、防沉迷 |
| economy | `economy-service` | `economy_db` | 50052 | 道具货币、商店、抽卡、拍卖、充值 |
| match | `match-service` | `match_db` | 50053 | 匹配队列、对局状态机、观战 |
| social | `social-service` | `social_db` | 50054 | 好友、公会、聊天、邮件 |
| admin | `admin-service` | `admin_db` | 50055 | GM 指令、RBAC、审计日志、维护模式 |
| batch | `batch-service` | — | — | 批处理 DAG 编排（进行中） |

### 3.2 扩展域

在 6 核心域之外，游戏性相关能力按域拆分，各自独立部署：

`scene-service`（场景与单位）、`battle-service`（战斗引擎/PvP/Boss/公会战）、`card-service`（卡牌）、`guild-service`（公会）、`activity-service`（节日活动/签到/通行证）、`replay-service` + `replay-extra-service`（录像）、`leaderboard-service` + `leaderboard-extra-service`（排行榜）、`i18n-service`（多语言）、`pvp-full-service`（PvP 赛季）、`operate-service`（礼包/充值/推送）、`social-extra-service`、`gm-extra-service`（HTTP 语义封装）。

### 3.3 平台层

| crate | 职责 |
|---|---|
| `shared-platform` | gRPC 客户端/服务端工厂、Outbox、messaging、DLQ、retry、mTLS、证书轮换、RBAC、metrics、JSON 日志、tracing |
| `cluster-ops` | 集群运营控制面、每功能原子升级（PFAU）、节点状态、OLU 运维负荷上报 |
| `function-plane` | WASM 插件宿主：注册表、网关、宿主加载、合约校验 |

---

## 4. 通信模型

### 4.1 同步：gRPC

- 全域间同步调用走 **gRPC（tonic 0.12）**，契约使用 protobuf
- Proto 按域隔离：每个域自持 `proto/<domain>/v1/<domain>.proto`
- 共享类型集中在 `shared-platform/proto/common/v1/common.proto`
- 全链路 **mTLS 双向认证**（rustls 0.23 + ring），无明文通道

### 4.2 异步：NATS + Outbox

- 跨域最终一致场景走 **NATS 事件总线**
- 本地事务与事件发布通过 **Outbox 模式**保证原子性（自研，见 [Messaging and Saga](Messaging-and-Saga)）
- 消费失败进入 **DLQ（死信队列）**，配合 retry 策略

### 4.3 一致性策略

跨域强一致需求（如玩家购买商品的扣款与发货）通过 **Saga** 解决：

- 单一调解者（single mediator）原则
- 每个步骤具备幂等性
- 失败走补偿路径，补偿失败升级为人工处置
- 适用边界见 ADR-0015

---

## 5. 插件与功能挂载

新限界上下文（Atomic App）接入系统走**功能挂载架构**（ARC-018）标准流程：

1. 创建虚拟 workspace + 领域库/服务 bin
2. 定义 proto 契约与迁移
3. 挂载 CI 流水线与 Helm chart
4. 通过挂载/退场检查清单验收

活动与临时玩法类逻辑走 **WASM 沙箱插件**（ARC-021），由 `function-plane` 承载。系统**明确拒绝动态链接库加载**（ADR-0020），插件只以 Wasm/WAT 形式进入进程。

详见 [Plugin Function Plane](Plugin-Function-Plane)。

---

## 6. 可观测性

全链路采用 OpenTelemetry：`shared-platform` 内置 tracing 初始化、JSON 日志、span 辅助与 metrics 端点；域服务启动即注册 `grpc.health.v1.Health`，供 K8s `grpc_health_probe` 探针在 mTLS 下使用。

详见 [Observability](Observability)。

---

## 7. 相关文档

- 需求定义书（本编）`RGS-REQ-001` —— 需求体系最高位阶文档
- 基本设计书（元初设计）`RGS-BAS-001` —— 架构骨架主体文档
- 设计模式与核心算法总纲 `RGS-BAS-010` —— 全系统设计模式唯一权威索引
- 功能挂载架构 `RGS-BAS-002` / `RGS-DTL-002`
- 网络安全 `RGS-BAS-006` / `RGS-DTL-006`
- 弹性容量规划 `RGS-BAS-022` / `RGS-DTL-022`

以上均在仓库 [`docs/`](https://github.com/UlyssesLeoLee/RustGameServer/tree/main/docs) 目录内，编号体系说明见 [Documentation System](Documentation-System)。
