# gRPC API

## 1. 技术选型

| 项 | 选型 |
|---|---|
| 框架 | `tonic` 0.12 |
| 编码 | `prost` 0.13 + `prost-types` 0.13 |
| 代码生成 | `tonic-build` 0.12 |
| 传输安全 | mTLS（rustls 0.23 + ring），双向证书校验 |
| 健康检查 | `tonic-health` 0.12，暴露 `grpc.health.v1.Health` |

Proto 风格指南见仓库 `docs/13-实现规格/RGS-SPEC-CROSS-002_gRPC_Proto风格指南_v0.1.md`。

---

## 2. Proto 布局

每个域自持契约目录，互不共享：

```
crates/<domain>/proto/<domain>/v1/<domain>.proto
```

全仓共 23 份域契约文件：

| 契约 | 路径 |
|---|---|
| common | `crates/shared-platform/proto/common/v1/common.proto` |
| player | `crates/player-service/proto/player/v1/player.proto` |
| economy | `crates/economy-service/proto/economy/v1/economy.proto` |
| match | `crates/match-service/proto/match/v1/match.proto` |
| social | `crates/social-service/proto/social/v1/social.proto` |
| admin | `crates/admin-service/proto/admin/v1/admin.proto` |
| cluster_ops | `crates/cluster-ops/proto/cluster_ops/v1/cluster_ops.proto` |
| gm | `crates/gm-backend/proto/gm/v1/gm.proto` |
| activity | `crates/activity-service/proto/activity/v1/activity.proto` |
| battle | `crates/battle-service/proto/battle/v1/battle.proto` |
| card | `crates/card-service/proto/card/v1/card.proto` |
| guild | `crates/guild-service/proto/guild/v1/guild.proto` |
| i18n | `crates/i18n-service/proto/i18n/v1/i18n.proto` |
| leaderboard | `crates/leaderboard-service/proto/leaderboard/v1/leaderboard.proto` |
| leaderboard_extra | `crates/leaderboard-extra-service/proto/leaderboard_extra/v1/leaderboard_extra.proto` |
| network gateway | `crates/network-gateway/proto/gateway/v1/gateway.proto` |
| operate | `crates/operate-service/proto/operate/v1/operate.proto` |
| pvp_full | `crates/pvp-full-service/proto/pvp_full/v1/pvp_full.proto` |
| replay | `crates/replay-service/proto/replay/v1/replay.proto` |
| replay_extra | `crates/replay-extra-service/proto/replay_extra/v1/replay_extra.proto` |
| scene | `crates/scene-service/proto/scene/v1/scene.proto` |
| social_extra | `crates/social-extra-service/proto/social_extra/v1/social_extra.proto` |
| gm_extra | `crates/gm-extra-service/proto/gm_extra/v1/gm_extra.proto` |

包名统一为 `<domain>.v1`，便于 gRPC 反射与 grpcurl 调试。

---

## 3. 命名约定

| 元素 | 约定 | 示例 |
|---|---|---|
| package | `<domain>.v1` | `player.v1` |
| service | `<Domain>Service` | `PlayerService` |
| RPC | `PascalCase` 动词开头 | `GetPlayerProfile` |
| 消息类型 | `PascalCase` 名词 | `PlayerProfile` |
| 字段 | `snake_case` | `guild_id` |
| 枚举值 | `ENUM_NAME_VALUE` | `MATCH_STATUS_PLAYING` |

**公共类型归属**：`common.proto` 只放真正跨域复用的类型。域内专有类型留在域内——common 是耦合放大器。

---

## 4. 统一约定

### 健康检查

每个 service 都提供 `HealthCheck` RPC，同时注册 `grpc.health.v1.Health` 标准服务。K8s 探针使用 `grpc_health_probe` 在 mTLS 下探测，避免"端口通但服务不健康"的假阳性。

### 错误码

跨域统一错误码字典见 `RGS-SPEC-CROSS-001_错误码字典_v0.1.md`。各域 `error.rs` 负责把内部错误类型映射到 gRPC Status + 结构化错误详情。

### 字段级 API 设计

对外 API 的字段级设计在基本设计阶段确定（见 `RGS-BAS-001` 字段级 API 设计章节）。DTO 与领域实体的映射规则见 `RGS-SPEC-CROSS-004_DTO领域实体映射规则`。

---

## 5. 调试

```bash
# 需要 mTLS 证书
grpcurl -cacert ca.crt -cert client.crt -key client.key \
  localhost:50051 list

grpcurl -cacert ca.crt -cert client.crt -key client.key \
  -d '{"player_id":"..."}' \
  localhost:50051 player.v1.PlayerService/GetPlayer
```

服务需开启 gRPC server reflection 才能使用 `grpcurl` 的无参数 `list`。

仓库内 mTLS 探针脚本：

```bash
pwsh scripts/mtls-health-probe.ps1
pwsh scripts/mtls-9domain-probe.ps1
```

---

## 6. 跨域事件 Schema

除 gRPC 同步契约外，跨域异步事件有独立 Schema 字典：`RGS-SPEC-CROSS-003_跨域事件Schema字典_v0.1.md`。

事件的 subject 命名由 `shared-platform/src/subject.rs` 统一定义，避免各域自由发挥导致主题冲突。

---

## 7. 演进规则

- 契约**只增不改**：删除字段前先标记 deprecated 并保留至少一个版本周期
- 破坏性变更走新 package（`<domain>.v2`）而非原地修改
- 跨域调用必须携带 trace_id（传播规范见 `RGS-SPEC-CROSS-006_日志trace_id传播规范`）
- 契约变更需同步更新对应域的详细设计与可追溯性矩阵
