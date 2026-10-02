# Economy 域

> crate：`crates/economy-service` · 数据库：`economy_db` · gRPC：`50052` · 契约：`proto/economy/v1/economy.proto`

Economy 域是**虚拟经济的唯一权威**：所有道具、货币的增减都必须经过本域。道具与货币被统合为单一限界上下文（ADR-0007），避免出现"道具在 A 域、货币在 B 域"的分裂局面。

---

## 1. 职责边界

**属于本域：**

- 货币与道具的账本（余额、流水、幂等键）
- 商店（常规 / 神秘 / 点券 / 成长基金 / 特权 / 礼包）
- 抽卡（单抽、十连、免费、保底计数、UP 池）
- 拍卖行（挂单、竞价、一口价、关注、收藏、自动出价）
- 限时秒杀
- 礼包码兑换
- 充值订单、首充、月卡、成长基金领取
- 战利品掷骰与领取
- 兑换所、祈愿

**不属于本域：**

- 角色身份与存在性 —— 归 player 域
- 支付渠道 SDK 接入与收据校验 —— 平台内购合规由独立需求覆盖（ARC-038），本域只处理**域内账务状态**
- 对局奖励发放的触发判定 —— 归 match / battle 域，本域负责执行发放并保证幂等

---

## 2. 代码结构

```
crates/economy-service/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── service.rs        # gRPC service：各商店/抽卡/拍卖的编排
│   ├── repository.rs     # 账本、订单、活动记录的仓储
│   ├── db.rs
│   ├── entity.rs         # 账本条目、订单、抽卡状态
│   ├── saga.rs           # 跨域 Saga 协调（若存在）
│   ├── outbox.rs         # 事件发布（经 shared-platform）
│   └── error.rs
├── proto/economy/v1/economy.proto
├── migrations/
└── tests/
```

---

## 3. gRPC 接口概览

`service EconomyService` 的能力面按子域分组（完整清单见 proto）：

### 账户与基础

| RPC | 说明 |
|---|---|
| `GetAccount` | 账户总览（各类货币余额） |

### 拍卖行 Auction

| RPC | 说明 |
|---|---|
| `CreateAuction` / `BidAuction` / `CancelAuction` | 挂单 / 竞价 / 撤单 |
| `ListAuction` / `AuctionMyListings` / `AuctionMyBids` | 列表与我的挂单/竞价 |
| `AuctionBuyout` / `AuctionRelist` / `AuctionAutoBid` | 一口价 / 重新挂单 / 自动出价 |
| `AuctionSearch` / `AuctionSavedSearch` / `AuctionWatchList` | 搜索与关注 |
| `AuctionWatch` / `AuctionUnwatch` | 关注管理 |
| `GetTradeHistory` | 交易历史 |

### 商店 Shop

`ShopList` / `ShopBuy` / `ShopRefresh` / `ShopRecord` / `MysteryShopList` / `MysteryShopBuy` / `MysteryShopRefresh` / `MysteryShopUnlock` / `ExchangeList` / `ExchangeDo` / `ExchangeRecord` / `PointShopList` / `PointShopBuy` / `WishList` / `WishDraw` / `WishReward`

### 抽卡 Summon

`SummonList` / `SummonInfo` / `SummonSinglePull` / `SummonTenPull` / `SummonFree` / `SummonPity` / `SummonShareReward` / `SummonRecord` / `SummonBoxList` / `SummonBoxUnlock` / `SummonFeaturedDraw` / `SummonResetPity` / `SummonExchange` / `SummonBannerList` / `SummonGuaranteedInfo`

### 充值与礼包

`GiftCodeRedeem` / `GiftCodeQuery` / `RechargeList` / `RechargeDo` / `RechargeOrderQuery` / `RechargeOrderFinish` / `MonthlyCardInfo` / `MonthlyCardClaim` / `MonthlyCardBuy` / `FirstRechargeList` / `FirstRechargeClaim` / `FirstRechargeStatus` / `PowerPackList` / `PowerPackBuy`

### 秒杀与基金

`FlashSaleList` / `FlashSaleInfo` / `FlashSaleBuy` / `FlashSaleCountdown` / `FlashSaleRecord` / `FlashSaleSubscribe` / `FlashSaleHot` / `FlashSaleRecommend` / `FlashSaleStock` / `FlashSaleClaim` / `FundList` / `FundBuy` / `FundClaim` / `FundStatus` / `FundProgress` / `PrivilegeList` / `PrivilegeActivate` / `PrivilegeBuy` / `PrivilegeDaily` / `PrivilegeRewards`

### 战利品与活动

`LootRoll` / `LootClaim` / `ActivityList` / `ActivityClaim` / `ActivityTemplate` / `ActivityProgress` / `ActivitySubscribe` / `HealthCheck`

---

## 4. 账本与一致性

### 幂等

所有写操作接受幂等键，重复请求返回首次结果而非重复扣减。客户端重试、网络抖动、消息重投均依赖此机制。

### Outbox

余额变更与事件发布在同一事务内写入 Outbox 表，由 relay 异步投递到 NATS，避免"扣了款没发事件"或"发了事件没扣款"。详见 [Messaging and Saga](Messaging-and-Saga)。

### Saga

跨域购买类操作（如"扣货币 → 发道具 → 记账"）走 Saga：

- 单一调解者（single mediator）原则，见 ADR-0015
- 每步补偿路径必须显式定义
- 补偿失败进入人工处置队列

玩家间交易是 Saga 的典型用例，其物理 DDL（`trade_offers` / `trade_audit_logs`）与完整伪代码见 `RGS-DTL-015`。

---

## 5. 抽卡保底

抽卡是最容易产生一致性问题的场景，本域的实现要点：

- **保底计数持久化**：`SummonPity` 返回当前保底进度，`SummonResetPity` 用于重置
- **十连与单抽共享计数**：保底状态不因单抽/十连切换而重置
- **UP 池保证**：`SummonGuaranteedInfo` 暴露当前 UP 角色的必出进度
- **免费抽**：`SummonFree` 独立于付费池，不消耗保底

---

## 6. 数据模型要点

- 三张核心表族：**账本条目**（不可变流水）、**订单**（购买/充值/秒杀）、**活动状态**（保底计数/基金进度/特权状态）
- 遵循 `RGS-SPEC-CROSS-005` 数据库命名约定
- 业务逻辑**不入库**（ADR-0022）：存储过程不承载业务规则，仅在有明确评审记录时例外
- 存储过程使用边界见 `RGS-BAS-007`

---

## 7. 测试

```bash
cargo test -p economy-service --lib
```

涉及金额与保底计数的逻辑必须有属性测试（proptest）覆盖，验证"任意输入序列下总账目守恒"这类不变量。
