# Match 域

> crate：`crates/match-service` · 数据库：`match_db` · gRPC：`50053` · 契约：`proto/match/v1/match.proto`

Match 域负责**匹配与对局**。对局是强状态、短生命周期的对象，与玩家的长期数据分属不同库——这是本域存在的核心理由。

---

## 1. 职责边界

**属于本域：**

- 匹配队列（入队、取消、状态查询、撮合）
- 对局创建、加入、退出、状态维护
- 对局内的操作提交（`SubmitMove`）
- 观战与状态订阅推送（`SubscribeMatch`）
- 对局 ID 的分配与生命周期管理

**不属于本域：**

- 战斗结算的具体计算 —— 由 `battle-service` 承担
- 玩家长期数据（角色、资产、段位）—— 归 player / economy / pvp-full 域
- 奖励发放 —— Match 域**触发**发放，economy 域**执行**发放

---

## 2. 对局状态机

对局状态机是本域的核心资产，物理/实现级设计见 `RGS-DTL-001`（§tick 循环 / AOI / 对局状态机伪代码）。

典型状态流转：

```
  创建 → 等待中(Waiting) → 准备中(Preparing) → 进行中(Playing) → 结算中(Settling) → 已结束(Finished)
            │                   │                  │                    │
            └── 人数不足/超时 → 已取消(Cancelled) ──┴────────────────────┘
```

关键约束：

- **tick 循环**：进行中对局按固定频率推进，服务重启后可从快照恢复
- **AOI（Area of Interest）**：仅向玩家推送其视野范围内的实体变化
- **状态迁移必须有持久化**：进程崩溃后不能丢失对局状态

---

## 3. gRPC 接口

`service MatchService`：

| RPC | 说明 |
|---|---|
| `GetMatch` | 查询对局 |
| `EnqueueMatchmaking` | 加入匹配队列 |
| `CancelMatchmaking` | 取消匹配 |
| `GetMatchmakingStatus` | 查询匹配状态 |
| `CreateMatch` | 创建对局 |
| `JoinMatch` | 加入对局 |
| `LeaveMatch` | 离开对局 |
| `GetMatchState` | 对局状态快照 |
| `SubmitMove` | 提交对局内操作 |
| `SubscribeMatch` | 订阅对局事件流 |
| `HealthCheck` | 健康检查 |

> 实时同步采用**状态同步 + 客户端预测与和解**的方案（ADR-0002），而非全量帧同步。`SubscribeMatch` 承载服务端权威状态的增量下发。

---

## 4. Actor 粒度

Actor 粒度定为**场景单位**，玩家作为 ECS 实体挂载在场景中（ADR-0001）。

这决定了：
- 一个场景对应一个对局实例
- 玩家的位置与状态是实体属性，不是对局本身的属性
- 场景服务（`scene-service`）与对局服务（`match-service`）职责分离

---

## 5. 匹配策略

匹配队列的实现支持：

- 按模式（mode）与分段（rank range）分池
- 匹配成功后由撮合器创建对局并分配 ID
- 匹配过程中玩家可随时取消
- 匹配状态对外可查询，避免客户端盲等

具体的匹配算法（Elo、Glicko 或其他）与分段膨胀控制策略，在本域详细设计（`RGS-DTL` 系列）中定义。

---

## 6. 跨域交互

Match 域在撮合与结算两个环节与外部交互：

```
  撮合前 ──gRPC──> player 域     拉取玩家状态（是否在战斗中 / 是否封禁）
         ──gRPC──> pvp-full 域   拉取段位（若模式为排位）
         
  结算后 ──事件──> economy 域    发放奖励（幂等键 = 对局 ID）
         ──事件──> leaderboard 域 更新排行
         ──事件──> replay 域     触发录像保存
```

**所有跨域写操作必须幂等**：对局结算可能因重试被多次触发，奖励发放需靠幂等键去重。

---

## 7. 数据与状态

- 对局元数据持久化在 `match_db`（迁移目录 `crates/match-service/migrations/`）
- 实时对局状态以内存为主 + 定期快照，重启后从快照恢复
- 已结束对局按保留策略归档或清理

---

## 8. 测试

```bash
cargo test -p match-service --lib
```

对局状态机的迁移完整性（所有可达状态的可达性与不可达性）应有穷举测试覆盖——状态机 bug 通常表现为"卡在不可能的状态"，穷举迁移表比随机测试有效得多。
