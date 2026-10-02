# Player 域

> crate：`crates/player-service` · 数据库：`player_db` · gRPC：`50051` · 契约：`proto/player/v1/player.proto`

Player 域是玩家身份与长期资产容器的**唯一事实来源**。所有跨域请求最终都要回到本域确认"这个玩家是谁、当前处于什么状态"。

---

## 1. 职责边界

**属于本域：**

- 账号与角色的身份、生命周期、登录态
- 卡组（deck）的创建、修改、分享
- 角色维度的资产**查询**（只读投影）
- 头像 / 头像框
- 防沉迷校验、强制下线
- 会话 epoch 管理（重连语义）

**不属于本域：**

- 资产的**所有权与变更** —— 归 economy 域。player 域只提供查询，扣减/发放必须由 economy 域执行
- 公会关系 —— 归 social / guild 域
- 对局状态 —— 归 match 域

详细设计见 `RGS-DTL-036_Player域_详细设计书`（五域契约骨架，定义 Player 独立 App 与 player_db 边界、会话 epoch、插件宿主契约）。

---

## 2. 代码结构

```
crates/player-service/
├── src/
│   ├── main.rs        # 进程入口：配置加载、gRPC server 启动、优雅停机
│   ├── lib.rs         # 库入口，导出服务与仓储
│   ├── service.rs     # gRPC service 实现（业务编排）
│   ├── repository.rs  # 仓储抽象（trait + Postgres 实现）
│   ├── db.rs          # 连接池、事务边界
│   ├── entity.rs      # 领域实体
│   ├── proto.rs       # 生成代码 include
│   └── error.rs       # 错误类型到 gRPC Status 的映射
├── proto/player/v1/player.proto
├── migrations/        # SQLx 迁移
└── tests/
```

分层约定：`service.rs` 只做编排与校验，持久化一律经 `repository.rs`；`db.rs` 持有连接池与事务边界。

---

## 3. gRPC 接口

`service PlayerService`：

### 身份与角色

| RPC | 说明 |
|---|---|
| `GetPlayer` | 玩家基础信息 |
| `GetPlayerProfile` | 玩家档案 |
| `UpdatePlayerProfile` | 更新档案 |
| `CreateCharacter` | 创建角色 |
| `LoginCharacter` | 登录角色 |
| `ReconnectCharacter` | 重连续接 |
| `GetCharacterProfile` | 角色档案 |
| `GetCharacterInfo` | 角色详情 |
| `RenameCharacter` | 重命名 |
| `GetCharacterAssets` | 角色资产查询（只读） |

### 卡组

| RPC | 说明 |
|---|---|
| `CreateDeck` / `GetDeck` / `UpdateDeck` / `DeleteDeck` | 卡组 CRUD |
| `ListDecks` | 卡组列表 |
| `ShareDeck` / `GetSharedDeck` | 卡组分享与拉取 |

### 外观

| RPC | 说明 |
|---|---|
| `GetAvatarList` | 头像列表 |
| `SetAvatar` | 设置头像 |

### 会话与合规

| RPC | 说明 |
|---|---|
| `GetServerTime` | 服务器时间（对客户端时间校准） |
| `GuestModeTimeout` | 游客模式超时 |
| `AntiAddictionCheck` | 防沉迷校验 |
| `ForceDisconnect` | 强制下线 |
| `EnterBackground` | 进入后台 |
| `Heartbeat` | 心跳保活 |

### 通用

| RPC | 说明 |
|---|---|
| `HealthCheck` | 健康检查（配合 `grpc_health_probe` 探针） |

---

## 4. 数据模型要点

- 迁移文件位于 `crates/player-service/migrations/`，采用 **Expand-Contract** 模式（见 [Database](Database)）
- 跨表外键的创建顺序需要注意：PostgreSQL 不支持前向引用外键，建表后再用 `ALTER TABLE` 补约束
- 主键风格：player 域保留 UUID，同时提供 `player_seq` / `character_seq` 权威数值列，供 BIGINT 风格的域通过 gRPC 引用（跨库标识映射机制，见 `RGS-DTL-001` §12）

---

## 5. 会话与重连

会话以 **epoch** 标识。重连时客户端携带原 epoch：

- epoch 有效 → 正常恢复会话
- epoch 失效（已被顶号或超时） → 拒绝并要求重新登录

`Heartbeat` 用于维持会话活性；服务端检测到心跳超时可触发 `ForceDisconnect` 语义。

---

## 6. 测试

```bash
cargo test -p player-service --lib
cargo test -p player-service --tests
```

- **UT**：`src/` 内的仓储与服务单元测试，使用 `InMemory*Repository`
- **IT**：基于真实 PostgreSQL 的集成测试，测试用迁移位于 `crates/player-service/tests/migrations/`

`rgs-testkit` 提供了统一的测试夹具与 mTLS 测试通道，详见 [Tools](Tools)。

---

## 7. 常见调用方

| 调用方 | 典型场景 |
|---|---|
| economy 域 | 购买前确认玩家状态与资产 |
| match 域 | 匹配前拉取玩家战力/段位 |
| social 域 | 展示玩家名片 |
| admin 域 | 封禁校验、补偿发放 |
| scene / battle 域 | 进入场景、进入战斗前的身份确认 |
