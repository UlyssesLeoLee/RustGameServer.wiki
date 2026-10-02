# RustGameServer Wiki

> 分布式游戏服务器 · Rust + gRPC · 6 域限界上下文 + 平台层
> 仓库：[github.com/UlyssesLeoLee/RustGameServer](https://github.com/UlyssesLeoLee/RustGameServer)

RustGameServer（RGS）是一个用 Rust 实现的分布式游戏服务器后端。项目以**限界上下文**为单位拆分业务域，每个域拥有独立的服务进程、独立数据库和独立 gRPC 契约；跨域一致性通过 Saga + Outbox 事件模式解决；活动与临时玩法以 WASM 插件形式热插拔，不使用动态链接库。

文档体系遵循日本 IPA（独立行政法人情报处理推进机构）《要件定義書》标准框架，采用「需求定义书（REQ）→ 基本设计书（BAS）→ 详细设计书（DTL）」三层位阶。

---

## 快速导航

### 入门

| 页面 | 内容 |
|---|---|
| [Getting Started](Getting-Started) | 环境准备、构建、本地起服务、常见问题 |
| [Architecture](Architecture) | 总体架构、域划分、通信模型、一致性策略 |

### 业务域

| 页面 | 内容 |
|---|---|
| [Domains](Domains) | 6 域总览与职责边界 |
| [Player Domain](Player-Domain) | 账号、角色、卡组、资产 |
| [Economy Domain](Economy-Domain) | 道具货币、商店、抽卡、拍卖 |
| [Match Domain](Match-Domain) | 匹配、对局状态机 |
| [Social Domain](Social-Domain) | 好友、公会、聊天、邮件 |
| [Admin Domain](Admin-Domain) | GM 后台、RBAC、审计、维护模式 |
| [Batch Domain](Batch-Domain) | 批处理 DAG（进行中） |

### 平台与基础设施

| 页面 | 内容 |
|---|---|
| [Platform Layer](Platform-Layer) | shared-platform / cluster-ops / function-plane |
| [gRPC API](gRPC-API) | Proto 布局、命名约定、错误码 |
| [Database](Database) | 6 独立库、命名规范、迁移、Outbox |
| [Messaging and Saga](Messaging-and-Saga) | NATS 事件总线、Outbox、补偿 |
| [Plugin Function Plane](Plugin-Function-Plane) | WASM 插件热插拔 |
| [Security](Security) | mTLS、RBAC、密钥轮换、网络策略 |
| [Observability](Observability) | Metrics、Tracing、Grafana、告警 |
| [Deployment](Deployment) | docker compose dev、k3s、证书签发 |

### 工程实践

| 页面 | 内容 |
|---|---|
| [Testing](Testing) | L1 / L1.1 / L1.2 验证阶梯、e2e-smoke |
| [Contributing](Contributing) | 分支模型、commit 规范、worktree 并行 |
| [Documentation System](Documentation-System) | IPA 三层文档体系、编号规则、ADR |
| [Tools](Tools) | rgs-testkit / rgs-certgen / rgs-arc-olu 等工具 |
| [Roadmap](Roadmap) | 域建设进度与当前阶段 |
| [FAQ](FAQ) | 高频问题与已知缺口 |

---

## 技术栈速览

| 维度 | 选型 |
|---|---|
| 语言 | Rust 1.98.1（`rust-toolchain.toml` 锁定） |
| 通信 | gRPC / tonic 0.12 + prost 0.13，mTLS 双向认证 |
| 数据库 | PostgreSQL 18.6，6 域各自独立库，sqlx 0.8 |
| 事件总线 | NATS（`async-nats` 0.42） |
| 缓存 | Valkey |
| 插件运行时 | Wasmtime 19 + WAT 文本格式 |
| 可观测性 | tracing + OpenTelemetry + Prometheus + Grafana |
| 部署 | docker compose（dev）/ k3s（集成与生产） |
| 许可 | Apache-2.0 + 附加商业使用条款 |

---

## 快速命令

```bash
# 编译校验（最快，全 workspace 测试目标）
cargo check --tests

# 库单元测试
cargo test --lib

# 起本地 6 库 + 5 域服务
docker compose --profile dev -f docker/compose/docker-compose.yml up -d

# 端到端冒烟（12 probe）
pwsh scripts/e2e-smoke.ps1 -Json
```

---

## 许可

本项目采用双许可结构：

- **Apache License 2.0** —— 学习、内部评估、贡献代码等非商业场景
- **Apache-2.0 + 附加商业使用条款** —— 商业性生产使用需取得授权

完整条款见仓库根目录 [`LICENSE`](https://github.com/UlyssesLeoLee/RustGameServer/blob/main/LICENSE) 与 [`COMMERCIAL-LICENSE.md`](https://github.com/UlyssesLeoLee/RustGameServer/blob/main/COMMERCIAL-LICENSE.md)。
