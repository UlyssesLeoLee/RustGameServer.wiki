# Roadmap

> 本页描述**当前状态**。进度以仓库实际代码与文档为准，wiki 不作为进度的唯一事实来源。

---

## 1. 总体阶段

RGS 遵循「需求 → 基本设计 → 详细设计 → 实现 → 验证」的推进链路。设计层已形成完整体系，实现层按域推进。

| 阶段 | 状态 |
|---|---|
| 需求定义（REQ） | 主体完成，多数文档处于「待评审」 |
| 基本设计（BAS） | 主体完成 |
| 详细设计（DTL） | 主体完成，核心域已交付物理级设计 |
| 实现规格（IMPL / SPEC） | 已建立跨域规格与实施约定 |
| 域实现 | 进行中，按域推进 |
| 部署与验证 | k3s 集成环境已建立 |

---

## 2. 域建设状态

### 核心 6 域

| 域 | 状态 | 备注 |
|---|---|---|
| player | 已实现 | 域测试覆盖已建立，RACI 文档 v1.1 |
| economy | 已实现 | 域测试覆盖已建立，RACI 文档 v1.1 |
| match | 已实现 | 域测试覆盖已建立，RACI 文档 v1.1 |
| social | 已实现 | 域测试覆盖已建立，RACI 文档 v1.1 |
| admin | 已实现 | 域测试覆盖已建立，RACI 文档 v1.1 |
| batch | **骨架阶段** | 仅 `src/main.rs`，无契约与迁移 |

### 扩展域

已建立 proto 契约与 crate 结构的域：

`activity` · `battle` · `card` · `guild` · `i18n` · `leaderboard` · `leaderboard-extra` · `network-gateway` · `operate` · `pvp-full` · `replay` · `replay-extra` · `scene` · `social-extra` · `gm-extra` · `gm-backend`

各域的实现深度差异较大，落地进度以代码为准。

---

## 3. 平台层状态

| 组件 | 状态 |
|---|---|
| `shared-platform` | 功能完整：messaging / outbox / TLS / RBAC / metrics / DLQ / retry / 证书轮换 |
| `cluster-ops` | 已实现：控制面、PFAU、节点状态、OLU 上报 |
| `function-plane` | 已实现：WASM 宿主、注册表、网关、合约校验，测试覆盖完整 |

---

## 4. 基础设施状态

| 项 | 状态 |
|---|---|
| PostgreSQL 18.6 × 6 | 就绪（compose dev profile） |
| NATS 事件总线 | 就绪（ADR-0060 选型） |
| Valkey 缓存 | 就绪（ADR-0059 选型） |
| k3s 集成环境 | 已建立 |
| mTLS 全链路 | 已接入（rustls + ring） |
| Prometheus / Grafana / OTel | 就绪，预置看板与告警规则 |
| WASM 插件运行时 | 就绪（Wasmtime 19 + WAT） |

---

## 5. 推进中的重点

### 设计侧

- 需求文档的评审推进（多数仍为「待评审」状态）
- 详细设计中的 TBD 项收敛：包括多区域方案、限流阈值、渲染库选型、`AnalyticsStore` 选型、地区合规规则等
- 运维负荷预算（ARC-026）机制落地

### 实现侧

- `batch-service` 从骨架到可用
- 各扩展域的实现深度补齐
- 跨域 saga 的端到端验证

### 验证侧

- 需求 → 设计 → 实现 → 验证的追溯链机械校验（CI 门禁）
- 集成测试环境的稳定性（减少已知基础设施失败导致的误判）
- 覆盖率基线建立

---

## 6. 已知待定项（TBD）

设计文档中明确推迟的关键选型：

| TBD | 内容 |
|---|---|
| TBD-SEC-001 | DDoS / WAF 选型 —— 已定 OpenResty + Coraza + OWASP CRS |
| TBD-SEC-002 | 密钥管理中间件 —— 已定 OpenBao |
| TBD-SEC-003 | 限流阈值最终校准 |
| TBD-PLG-001 | 沙箱脚本引擎 —— 已定 Rhai（纯 Rust MIT） |
| TBD-INF-002 | 日志聚合后端 / `AnalyticsStore` 选型 |
| TBD-IDN-001 | `ComplianceRuleSet` 地区取值（待法务审查） |
| TBD-PLT-001 | 平台内购追回方式选型 |
| TBD-VIZ-001 / TBD-VIZ-002 | GM 画布渲染库 / 节点聚类算法 |
| TBD-CAP-001 / TBD-CAP-002 | T3 多区域方案的最终校准值 |
| TBD-GOV-001 | 版本回滚时限最终值 |

---

## 7. 文档侧

- 691 篇文档，多数处于「待评审」状态
- DDD Review 二审流程已建立，材料需经两审
- 追溯性矩阵（附件C）随实现推进持续更新
- 架构决策持续沉淀于 ADR

---

## 8. 贡献

推进任何一项前：

1. 确认对应的 REQ / BAS / DTL 文档编号
2. 按 [Contributing](Contributing) 的验证阶梯与 commit 规范执行
3. 涉及契约 / schema / 设计决策的变更，同步更新文档并登记 ADR
