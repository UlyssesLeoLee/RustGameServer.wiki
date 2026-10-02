# Admin 域

> crate：`crates/admin-service` · 数据库：`admin_db` · gRPC：`50055` · 契约：`proto/admin/v1/admin.proto`
> 配套：`crates/gm-backend`（HTTP 控制台后端）· `crates/gm-extra-service`（HTTP 语义扩展）

Admin 域是**运营管控的唯一入口**。所有对玩家可见的运营动作（封禁、补偿、维护模式）都经过本域，并强制留痕。

---

## 1. 职责边界

**属于本域：**

- GM 指令的统一入口与指令目录
- 封禁 / 解封
- 补偿发放
- 维护模式切换与传播
- 审计日志（谁、何时、做了什么、结果如何）
- RBAC 角色矩阵校验
- 运行时受限控制通道

**不属于本域：**

- 管控动作的**实际执行** —— 本域下达指令并留痕，业务域各自执行
- 集群级编排（部署、原子升级）—— 归 `cluster-ops` 控制面
- 告警通道的投递 —— 告警推送组件在运维侧，本域只提供查询

---

## 2. 设计原则

### 爆炸半径限制

管控指令按影响面分级。影响全服的操作（维护模式、全服补偿）需要更高权限等级，并受运行时受限控制通道的速率与并发限制。

### 单一入口

不允许多个域各自实现"封禁"。封禁状态由 admin 域持有，其他域在关键路径上校验。

---

## 3. gRPC 接口

`service AdminService`：

| RPC | 说明 |
|---|---|
| `GetAdminOp` | 查询可用管控操作目录 |
| `BanAccount` | 封禁账号 |
| `GrantCompensation` | 发放补偿 |
| `SetMaintenance` | 切换维护模式 |
| `QueryAuditLog` | 查询审计日志 |
| `HealthCheck` | 健康检查 |

`service GmBackend`（`crates/gm-backend/proto/gm/v1/gm.proto`）—— 控制台后端，RPC 面与 AdminService 对齐：

| RPC | 说明 |
|---|---|
| `HealthView` | 控制台健康视图 |
| `BanAccount` / `GrantCompensation` / `SetMaintenance` / `QueryAuditLog` | 同上 |

`service GmExtraService`（`crates/gm-extra-service`）—— HTTP 语义扩展：

| RPC | 说明 |
|---|---|
| `BanAccount` / `UnbanAccount` | 封禁 / 解封 |
| `MutePlayer` / `UnmutePlayer` | 禁言 / 解除禁言 |
| `KickPlayer` | 踢下线 |
| `SetWorldLevel` / `GetWorldLevel` | 世界等级 |
| `Broadcast` | 全服公告 |
| `GetAuditLog` | 审计日志 |
| `HealthCheck` | 健康检查 |

---

## 4. RBAC 角色矩阵

RBAC 校验在 **handler 入口**执行，不下沉到 trait 层。

设计取舍：RBAC 判定属于入口关注点（谁能调这个接口），而非仓储层关注点（数据怎么存）。下沉会让仓储层背负 HTTP/gRPC 语义。

角色矩阵的定义见 `RGS-SPEC-CROSS-007` 跨域 RBAC 角色矩阵，以及 `RGS-BAS-003` 中 AdminService 的字段级 API 扩展与 RBAC 矩阵扩展章节。

`shared-platform` 提供 `rbac.rs` 承载通用 RBAC 原语，域内定义具体矩阵。

---

## 5. 审计日志

### 写入策略

每次管控动作**同步写入**审计日志，与业务动作在同一请求内完成。审计写入失败则整个管控动作失败（fail-closed）——审计缺失的管控动作等于没有管控。

### 启动校验

服务启动时对审计日志做**增量 verify**：

- 校验范围：**最近 1000 条 / 24 小时**，不是全表
- **真实篡改** → fail-closed，拒绝启动
- **基础设施类失败**（如审计表暂时不可读）→ warning 并继续启动

全表校验在数据量增长后不可行，增量窗口是性能与安全性的折中。

---

## 6. 维护模式

`SetMaintenance` 触发维护模式，传播路径：

```
AdminService 写入维护状态
      ↓ Outbox
   事件总线（NATS）
      ↓
  各域服务订阅并进入维护态
      ↓
  新请求返回"服务器维护中"，存量请求正常完成
```

维护模式是**软状态**：不强制下线进程，只拒绝新进入的请求，保证可在维护窗口内滚动完成。

---

## 7. K8s 运维工单

K8s 层的运维操作（扩缩容、重启、配置变更）通过运维工单（`ops_ticket`）流程管理，与 GM 指令分离。工单的最终 DDL 细节留待详细设计阶段确认。

相关设计见 `RGS-BAS-003` / `RGS-DTL-003`。

---

## 8. 测试

```bash
cargo test -p admin-service --lib
cargo test -p gm-backend --lib
```

RBAC 矩阵必须有**穷举测试**：每个角色 × 每个管控操作的结果必须逐一断言，不允许"抽查几个用例"。

审计写入的 fail-closed 行为应有故障注入测试：模拟审计表不可写，断言管控动作被拒绝而非静默成功。
