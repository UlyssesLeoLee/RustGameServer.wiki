# 数据库

## 1. 核心原则：域独立库

**每个域持有独立数据库，域之间禁止跨库访问**（ARC-008）。

这是本项目最重要的数据架构决策。代价是跨域 join 不可用、需要跨域最终一致；收益是：

- 域可独立演进、独立扩容、独立分片
- 单域故障不扩散
- 数据所有权清晰，边界不会因为"顺手查一下"而被侵蚀

---

## 2. 6 个独立数据库

| 数据库 | 归属 | 主机端口（dev） | 连接名 |
|---|---|---|---|
| `player_db` | player 域 | 15432 | `PLAYER_DB_*` |
| `economy_db` | economy 域 | 15433 | `ECONOMY_DB_*` |
| `match_db` | match 域 | 15434 | `MATCH_DB_*` |
| `social_db` | social 域 | 15435 | `SOCIAL_DB_*` |
| `admin_db` | admin 域 | 15436 | `ADMIN_DB_*` |
| `cluster_ops_db` | cluster-ops 控制面 | 15437 | `CLUSTER_OPS_DB_*` |

统一使用 **PostgreSQL 18.6**，每个库有独立的数据卷与独立账号。

域服务各自持有独立的 `DATABASE_URL`，不做连接串拼接共享。

---

## 3. 迁移规范

### Expand-Contract

破坏性 schema 变更走三阶段：

1. **Expand**：新增兼容结构（新列 / 新表），双写
2. **Migrate**：回填历史数据，切换读路径
3. **Contract**：删除旧结构

每阶段独立发布，中间态向后兼容。禁止在一次发布内同时删旧列加新列。

### 迁移工具

使用 **SQLx 0.8** 的 `migrate!` 宏，迁移文件位于各域的 `migrations/` 目录：

```
crates/player-service/migrations/
crates/player-service/tests/migrations/   # 测试专用迁移，与运行时库分离
crates/economy-service/migrations/
crates/match-service/migrations/
crates/social-service/migrations/
crates/admin-service/migrations/
crates/cluster-ops/migrations/
crates/card-service/migrations/
crates/battle-service/migrations/
crates/i18n-service/migrations/
crates/leaderboard-service/migrations/
crates/replay-service/migrations/
crates/rgs-asset-download/migrations/
```

共 13 个迁移目录。`player-service` 的测试迁移与运行时迁移分开存放，使集成测试可以从干净的 schema 起步。

编码规范见 `RGS-IMPL-002_PG_编码规范_v0.1.md`。

### 跨表外键的创建顺序

PostgreSQL **不支持前向引用外键**。建表时若 A 表的外键指向尚未创建的 B 表，需要：

1. 先建表（不含该外键）
2. 建完所有表后用 `ALTER TABLE ... ADD CONSTRAINT` 补外键

直接按字母序建表并内联外键会在该表引用后创建的表时失败。

---

## 4. 命名规范

数据库对象命名约定见 `RGS-SPEC-CROSS-005_数据库命名约定_v0.1.md`，要点：

| 对象 | 约定 |
|---|---|
| 表 | 复数或业务实体名，`snake_case` |
| 主键 | `id` 或语义化命名 |
| 外键 | `<引用表单数>_id` |
| 索引 | `idx_<表>_<列>` |
| 唯一约束 | `uq_<表>_<语义>` |
| 时间列 | `created_at` / `updated_at`，`timestamptz` |
| 软删除 | `deleted_at`，可空 |

排他约束的命名同样规范化，例如批处理的集群级排他约束为 `uq_deploy_runs_cluster_running`（同一 `cluster_id` 同一时刻至多一个 RUNNING run）。

---

## 5. 业务逻辑不入库

**存储过程不承载业务规则**（ADR-0022）。

允许的存储过程用途：

- 批量数据维护
- 报表聚合
- 已评审并登记的例外场景

判定标准：把逻辑放进存储过程后，Rust 侧的单元测试是否还能覆盖它。如果不能，就是业务逻辑入库了。

例外需经评审并在文档中登记（见 `RGS-BAS-007` 存储过程例外评审流程）。

---

## 6. 表设计分类

按数据的生命周期特征，表分三类，**分门别类设计**：

| 类别 | 特征 | 例子 |
|---|---|---|
| **Work（作业中）** | 流程中临时数据，session-bound，完成后清理 | 匹配池条目、临时缓冲 |
| **Transaction（事务流水）** | 事件流水，append-only，不可变 | 账本条目、审计日志、交易记录 |
| **Master（主数据）** | 参考数据，slowly changing | 道具定义、商店配置、卡牌图鉴 |

这三类的索引策略、分区策略、清理策略完全不同：流水表按时间分区、主数据表不分区但走版本化、作业表生命周期最短。

---

## 7. 跨库标识映射

player 域保留 UUID 主键，同时提供 `player_seq` / `character_seq` 权威数值列，供 BIGINT 风格的域引用。

原因：不同域的主键风格不一致（player 用 UUID，其他域用 BIGINT）。强行统一某一方的风格会让另一方承担转换成本。提供权威数值列让引用方按自己的风格存储，同时保留一个可回查的权威来源。

机制说明见 `RGS-DTL-001` §12 跨库标识映射机制。

---

## 8. 备份与恢复

备份恢复流程见 `RGS-BAS-007`。要点：

- 每个域库独立备份，粒度可独立调整
- 恢复演练按域进行，不要求同时恢复全部
- 流水表与主数据表的备份频率可以不同

---

## 9. 数据库设计文档

IPA 体系的数据库设计书位于 `docs/15-IPA-DB表设计书/`，各业务域的物理 DDL 在对应域的 `RGS-DTL-xxx` 详细设计书中交付。
