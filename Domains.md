# 域总览

RGS 的业务能力按**限界上下文**划分。每个域是一个 Atomic App：独立进程、独立数据库、独立 gRPC 契约、独立部署单元。

## 1. 核心 6 域

| 域 | crate | 数据库 | gRPC 端口 | 契约文件 |
|---|---|---|---|---|
| player | `crates/player-service` | `player_db` | 50051 | `proto/player/v1/player.proto` |
| economy | `crates/economy-service` | `economy_db` | 50052 | `proto/economy/v1/economy.proto` |
| match | `crates/match-service` | `match_db` | 50053 | `proto/match/v1/match.proto` |
| social | `crates/social-service` | `social_db` | 50054 | `proto/social/v1/social.proto` |
| admin | `crates/admin-service` | `admin_db` | 50055 | `proto/admin/v1/admin.proto` |
| batch | `crates/batch-service` | — | — | — |

控制面另持有 `cluster_ops_db`（见 `crates/cluster-ops`），与业务域库并列，合计 6 个独立 PostgreSQL 实例。

---

## 2. 各域定位

### player — 玩家身份与资产容器

账号与角色的唯一事实来源：注册登录、角色生命周期、卡组（deck）、头像、防沉迷校验、强制下线。角色维度的资产查询也在此域，但**资产的所有权与变更**归 economy 域。

→ 详见 [Player Domain](Player-Domain)

### economy — 虚拟经济与交易

道具与货币的统合限界上下文（ADR-0007）。覆盖商店、抽卡（保底机制）、拍卖行、限时秒杀、礼包码、充值与首充、成长基金、特权、抽奖等消费与产出闭环。跨域购买走 Saga。

→ 详见 [Economy Domain](Economy-Domain)

### match — 匹配与对局

匹配队列（matchmaking）、对局状态机、观战与订阅推送。对局是强状态、短生命周期对象，与玩家长期数据分属不同库。

→ 详见 [Match Domain](Match-Domain)

### social — 社交关系

公会（guild）的创建、解散、成员管理、捐献、技能升级；以及好友、聊天、邮件、主页访问等社交图谱能力。

→ 详见 [Social Domain](Social-Domain)

### admin — 运营管控

GM 指令的统一入口：封禁、补偿发放、维护模式切换、审计日志查询。内置 RBAC 矩阵，所有管控动作留痕。`gm-backend` 在此基础上提供 GM 控制台的 HTTP 语义封装。

→ 详见 [Admin Domain](Admin-Domain)

### batch — 批处理编排

跨域 DAG 形态的离线/准实时批处理调度。当前处于骨架阶段。

→ 详见 [Batch Domain](Batch-Domain)

---

## 3. 扩展域

游戏性能力按域独立拆分，避免单域膨胀：

| crate | 能力面 |
|---|---|
| `scene-service` | 场景进出、单位管理、地图网格、任务、伙伴、剧情、副本、Buff |
| `battle-service` | 战斗引擎、PvP、Boss、公会战、房间、矿场、护送、远征、秘境等 |
| `card-service` | 卡牌获取、卡组收藏、卡牌系列、抽包 |
| `guild-service` | 公会全量能力（与 social 域的公会面互补） |
| `activity-service` | 节日活动、签到、成就、通行证、回流玩家、推送 |
| `replay-service` / `replay-extra-service` | 录像保存/回放/分享/评论/视频 |
| `leaderboard-service` / `leaderboard-extra-service` | 排行榜、收藏进度、跨服榜 |
| `pvp-full-service` | PvP 赛季、段位、赛季通行证、匹配战绩 |
| `i18n-service` | 多语言文本拉取 |
| `operate-service` | 礼包、充值包、定时推送 |
| `network-gateway` | 路由注册与网关管理面 |
| `gm-extra-service` | GM 能力的 HTTP 语义扩展（禁言/踢线/公告/世界等级） |

---

## 4. 域间协作原则

1. **禁止跨库访问**：域 A 不得直接读写域 B 的数据库
2. **同步走 gRPC**：需要立即返回结果的调用走 gRPC 契约
3. **异步走事件**：状态传播、数据同步走 NATS 事件
4. **跨域写操作走 Saga**：涉及多域写入的业务操作必须定义补偿路径
5. **共享类型集中管理**：跨域公共消息类型放 `shared-platform/proto/common/v1/common.proto`

违反上述原则的变更应先走 DDD Review（见 [Documentation System](Documentation-System)）。

---

## 5. 新增一个域

新限界上下文接入走「功能挂载架构」标准流程（需求 ARC-018，设计 RGS-BAS-002 / RGS-DTL-002）：

1. 创建服务 crate 与独立数据库
2. 定义 proto 契约，公共类型引用 `common.proto`
3. 建立迁移目录与 CI 流水线
4. 编写 Helm chart 与 NetworkPolicy
5. 通过挂载检查清单验收

`function-plane` 承载的 WASM 插件是更轻量的替代路径，适合活动类临时玩法。详见 [Plugin Function Plane](Plugin-Function-Plane)。
