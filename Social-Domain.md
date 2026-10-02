# Social 域

> crate：`crates/social-service` · 数据库：`social_db` · gRPC：`50054` · 契约：`proto/social/v1/social.proto`
> 配套域：`crates/social-extra-service` · `crates/guild-service`

Social 域承载玩家间的社交关系与社交内容。

---

## 1. 职责边界

**属于本域：**

- 好友关系（添加、删除、列表、资料）
- 公会（创建、解散、公告、成员管理、晋升、退出、申请审批）
- 公会捐献与捐献排行
- 公会技能（升级、捐献加成、领取加成）
- 公会副本与公会战
- 邮件（发送、信箱、已读、附件领取、删除）
- 聊天（发送、历史拉取）
- 主页（获取、装扮、访问）

**不属于本域：**

- 公会战中的战斗计算 —— 归 `battle-service`
- 公会战 / 公会副本的战斗玩法 RPC —— 由 `battle-service` 与 `guild-service` 承担
- 邮件附件中的物品发放 —— 本域**触发**，economy 域**执行**

---

## 2. 代码结构

```
crates/social-service/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── service.rs
│   ├── repository.rs
│   ├── db.rs
│   ├── entity.rs
│   ├── outbox.rs
│   └── error.rs
├── proto/social/v1/social.proto
├── migrations/
└── tests/
```

扩展域：

- `crates/social-extra-service/` —— `SendMail` / `GetMailbox` / `ReadMail` / `ClaimMailAttachment` / `DeleteMail` / `AddFriend` / `RemoveFriend` / `GetFriendList` / `GetFriendProfile` / `GetHome` / `DecorateHome` / `VisitHome` / `SendChat` / `GetChatHistory`
- `crates/guild-service/` —— 公会全量能力（`CreateGuild` … `GetGuildWarLeaderboard`）

---

## 3. gRPC 接口

`service SocialService` 核心契约面：

| RPC | 说明 |
|---|---|
| `GetGuild` | 查询公会信息（聚合入口） |
| `HealthCheck` | 健康检查 |

公会的完整操作面在 `guild-service`（`proto/guild/v1/guild.proto`）：

| 分组 | RPC |
|---|---|
| 生命周期 | `CreateGuild` / `DisbandGuild` / `GetGuildInfo` / `UpdateGuildNotice` |
| 成员 | `GetMemberList` / `KickMember` / `PromoteMember` / `LeaveGuild` / `ApplyToGuild` / `ApproveApplication` / `RejectApplication` |
| 捐献 | `Donate` / `GetDonationRank` |
| 公会副本 | `GetGuildDungeonInfo` / `StartGuildDungeon` / `ReportGuildDungeonProgress` / `ClaimGuildDungeonReward` |
| 公会技能 | `GetGuildSkills` / `UpgradeGuildSkill` / `DonateToGuildSkill` / `ClaimGuildSkillBonus` |
| 商会 | `GetShippingRoutes` / `StartShipping` / `ClaimShippingReward` / `ListShippingHistory` |
| 公会战 | `GetGuildWarSchedule` / `JoinGuildWar` / `ReportGuildWarResult` / `GetGuildWarLeaderboard` |

---

## 4. 已知设计决策

以下为已拍板并落入实现的决策，修改前请先确认决策来源：

### 公会容量 50 vs 64

代码现状为 **50**，未擅自改为 64。该值转 social Lead 做业务确认。若需变更，应同步更新容量校验、UI 提示与相关测试。

### 退出公会后的会长转移

- `leave_guild` 属于下一轮实现范围
- 会长离开时的 leadership 转移规则：**转移给加入时间最早的剩余成员**
- 成员离开后，其 `player.profile.guild_id` 置空

### 推送投递

社交类推送走 **NATS**，不新增 FCM / APNs 直连。重试复用 economy 域的 outbox + saga 模式，失败消息需要 DLQ。

---

## 5. 邮件附件与幂等

领取邮件附件是典型的"跨域写 + 易重试"场景：

1. Social 域校验邮件归属与附件状态
2. 标记附件为"领取中"（本地事务）
3. 通过 economy 域执行发放，携带幂等键
4. 成功后标记"已领取"；失败回滚标记

步骤 2 与 4 的本地状态机保证重复点击不会重复发放。

---

## 6. 聊天

聊天消息经 NATS 分发：

- 发送方调用 `SendChat` 写入本地
- 通过 Outbox 发布到聊天主题
- 接收方订阅并推送

私聊与群聊的会话隔离、消息漫游、敏感词过滤的具体策略，在 `RGS-DTL` 系列中定义。

---

## 7. 测试

```bash
cargo test -p social-service --lib
cargo test -p social-extra-service --lib
cargo test -p guild-service --lib
```

成员管理类逻辑（踢人、晋升、退出、会长转移）应覆盖**权限矩阵测试**：不同角色在同一操作上的允许/拒绝组合必须逐一验证。
