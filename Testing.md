# 测试与验证

## 1. 验证阶梯 L1 / L1.1 / L1.2

项目的验证要求分三级，按变更范围选择。

| 级别 | 命令 | 限时 | 适用场景 |
|---|---|---|---|
| **L1** | `cargo check --tests` | 60s | **所有 commit** |
| **L1.1** | `cargo test --lib` | 120s | 5 域 main 分支 commit |
| **L1.2** | `cargo test --test '*' -- --test-threads=1` + 1 次业务级 mTLS 跑通 | 300s+ | 跨域 saga / 5 域主链路 |

L1.2 使用 `--test-threads=1` 串行执行：集成测试之间存在共享的数据库与端口，串行避免相互干扰。

### 为什么要有这套阶梯

这三级划分直接来自踩过的坑：

- 简报里写"DoD = cargo test 全过" → worker 卡在长编译轮询里出不来
- 简报里写"DoD = 不跑 cargo，只写不验" → 提交 38 个编译错误
- worker 用 `Start-Sleep` + `Get-Process cargo` 轮询 → 纯浪费轮次

因此：**简报里必须写明跑哪一级**，而不是笼统的"测试通过"。

### 变更类型 → 必跑级别

| 变更 | L1 | L1.1 | L1.2 |
|---|---|---|---|
| 文档、注释 | ✅ | | |
| 单域内部重构 | ✅ | ✅ | |
| 单域功能新增 | ✅ | ✅ | |
| 跨域接口变更 | ✅ | ✅ | ✅ |
| 跨域 saga 变更 | ✅ | ✅ | ✅ |
| 平台层变更 | ✅ | ✅ | ✅ |
| 数据库迁移 | ✅ | ✅ | ✅ |

---

## 2. 端到端冒烟

```bash
pwsh scripts/e2e-smoke.ps1 -Json    # PowerShell
bash scripts/e2e-smoke.sh           # Bash
```

12 个探针覆盖各域的基础可达性。**这是排查失败的基线**：

1. 先跑 e2e-smoke 取基线（哪些 probe 本来就是 FAIL 的）
2. 与新失败的测试逐项对照，判断是**新增失败**还是**已知基础设施问题**
3. 若是已知问题 → 跳过该测试，转基础设施诊断
4. 若是新增失败 → 按业务逻辑排查

跳过这一步会把基础设施故障误判为代码缺陷，浪费大量时间。

### mTLS 探针

```bash
pwsh scripts/mtls-health-probe.ps1    # 单域 mTLS 健康探测
pwsh scripts/mtls-9domain-probe.ps1   # 多域 mTLS 联通
```

### 回归

```bash
bash scripts/regression-smoke.sh
pwsh scripts/test-evidence.ps1
```

---

## 3. 测试分层

| 层 | 位置 | 运行方式 |
|---|---|---|
| 单元测试 | `crates/*/src/**` 内联 `#[cfg(test)]` | `cargo test --lib` |
| 集成测试 | `crates/*/tests/*.rs` | `cargo test --test '*'` |
| 端到端 | `scripts/e2e-smoke.*` | 需集群 / compose 环境 |
| 回归 | `scripts/regression-smoke.sh` | 需完整环境 |

### Mock 的使用约束

`crates/rgs-testkit` **明确不接受 InMemory mock** 作为通用测试替身。

写测试时优先使用域内 `src/` 已有的 `InMemory*Repository`；跨域场景用真实部署（k3s / compose），而不是自造内存实现。

理由：内存 mock 会与真实实现产生行为漂移，测试通过但线上失败。真实依赖的测试虽然慢，但测的是真实行为。

> **跨工具链选型前先查依赖**：决定引入新的 mock server 或测试框架前，先 grep workspace `Cargo.toml` 确认依赖是否已存在，并阅读 `rgs-testkit/src/lib.rs` 的强约束段。历史上曾因假设存在 axum/hyper 而浪费约 20 分钟。

---

## 4. 覆盖率

```bash
pwsh scripts/coverage.ps1
bash scripts/coverage.sh
```

后处理脚本：`extract-coverage.ps1` / `extract-coverage.js` / `extract-test-summary.js`。

---

## 5. 特殊测试要求

### 状态机

对局状态机（match 域）等有明确状态集合的组件，应做**迁移表穷举测试**——断言每个状态的可达性与不可达状态确实不可达。状态机 bug 通常表现为"卡在不可能的状态"，穷举比随机测试有效得多。

### RBAC 矩阵

角色 × 操作的组合必须**逐一断言**，不允许抽查。权限测试的价值在于完备性。

### 金额与计数不变量

economy 域的账目守恒、保底计数等关键不变量用**属性测试（proptest）** 覆盖，验证"任意输入序列下总账目守恒"这类性质。

示例：`crates/function-plane/tests/ut_proptest.rs`。

### 故障注入

fail-closed 行为（如审计写入失败时拒绝管控动作）需要故障注入测试，断言失败行为符合预期而非静默成功。

---

## 6. 集成测试基础设施

| 脚本 | 用途 |
|---|---|
| `scripts/test-integration.sh` | 集成测试入口 |
| `scripts/e2e-smoke.ps1` / `.sh` | 12 探针冒烟 |
| `scripts/regression-smoke.sh` | 回归冒烟 |
| `scripts/mtls-health-probe.ps1` | mTLS 健康探测 |
| `scripts/mtls-9domain-probe.ps1` | 9 域 mTLS 联通 |
| `scripts/coverage.ps1` / `.sh` | 覆盖率采集 |
| `scripts/test-evidence.ps1` | 测试证据汇总 |

### 集成测试前置条件

启动集成测试前必须完成（曾因遗漏导致测试无法开展）：

1. 创建 worktree
2. 确认 K8s Secret 中 TLS 证书位置
3. 导出证书到本地
4. 跑 e2e-smoke 确认基线（12 probe 应有 ≥10 PASS）
5. 再写第一个 ST 场景并跑通

---

## 7. 测试规范文档

| 文档 | 内容 |
|---|---|
| `RGS-IMPL-003` | SAST 静态分析规范 |
| `RGS-IMPL-004` | CR 代码审查规范 |
| `RGS-IMPL-005` | BUILD 构建规范 |
| `RGS-IMPL-006` | CI 持续集成规范 |
| `docs/06-测试与质量保障/` | 测试体系文档 |
| `docs/11-实施QA/` | 实施 QA 记录 |
