# 贡献指南

## 1. 分支模型

| 分支 | 用途 |
|---|---|
| `main` | 主分支，基线 |
| `dev` | 集成分支 |
| `agent/<agent>/<issue>` | Agent 工作分支 |
| `ut/<domain>` / `st/<feature>` | 按阶段与域划分的工作分支 |
| `chore/*` | 杂项（文档基线、格式、rustfmt） |

### 多 Agent 并行

多个 Agent 并行工作时的标准模式是 **One Lane = One Branch = One Worktree**：

```powershell
# 仓库内封装
pwsh scripts/worktree.ps1

# 或直接使用 git
git worktree add -b <prefix>/<domain> D:/rgs-<prefix>-<domain> main
```

每个 worktree 独立分支，互不干扰。

---

## 2. 并行派工的已知陷阱

### build dir 锁竞争

多个 worktree 并行 `cargo check --tests` 会争抢 build dir 锁，worker 报告"等待多轮编译"。

**处理方式**：为每个 worktree 设置独立的 target 目录。

```powershell
$env:CARGO_TARGET_DIR = "target-r1-<scope>"
```

并错峰启动（间隔约 30s），避免 cargo registry 锁争用。

### 派工简报必须写明

- 明确 DoD 级别（跑 L1 还是 L1.1）
- "不要 polling 多轮编译"
- "临时 log / `.txt` / `.tmp_search*` 不入 commit"
- 限时要求（到点必须有产出，占位 commit 也行）

### 5 worker 并发派工的三种模式

| 模式 | 做法 | 权衡 |
|---|---|---|
| 独立 worktree | 每个 worker 一个 worktree，各自 commit 后主会话 merge | 工作流最重，0 race condition |
| 写文件不 commit | worker 只写文件，主会话统一 `git add` + 一次 commit | 协调成本中等，0 race condition |
| 串行 | 一个 worker 依次做多域 | 最简单，但失去并行收益 |

> **历史教训**：5 个 worker 各自 `git add` + `git commit` 时会互相捕获 untracked 文件，导致 5 个域的文件被 3 个 commit 散收，commit 标题与内容不匹配。**默认采用第二种模式。**

### 禁止改写历史

不 `amend`、不 `rebase` 改写已推送的 commit、不用 `filter-branch`。异常留 audit commit 记录。

---

## 3. Commit 规范

仓库提供 commit message 模板：

```bash
git config commit.template .gitmessage
```

### 标题行

```
<type>(<scope>): <summary>
```

- 50 字符内
- 首字母小写
- 无句号

### type 枚举

| type | 用途 |
|---|---|
| `feat` | 新功能 |
| `fix` | bug 修复 |
| `docs` | 文档变更 |
| `chore` | 杂项（workspace / 工具 / 卫生） |
| `test` | 测试变更 |
| `refactor` | 重构 |
| `perf` | 性能优化 |

### scope 枚举

| 类别 | 取值 |
|---|---|
| 域 | `player` / `economy` / `match` / `social` / `admin` / `batch` |
| 平台 | `shared-platform` / `cluster-ops` / `gm-backend` / `function-plane` |
| 工具 | `rgs-testkit` / `rgs-arc-olu` / `rgs-certgen` / `rgs-hello` / `rgs-asset-download` / `rgs-overflow-alert` |
| 元 | `agents` / `critique` / `snapshot` / `wbs` / `closeout` / `verifier` |

### 正文结构

1. 详细说明（72 字符换行，段落空行分隔）
2. **DoD 段**：L1 / L1.1 / L1.2 三件套的实际状态
3. **Evidence 段**：commit SHA、file:line、测试函数名、监控指标
4. **签署段**：修订人
5. **派生约束守护段**：各条约束的 ✅ 状态

### 示例

```
fix(player): 修正 wins_le_total 统计口径 (#4 player profile)

角色胜场累计未排除掉线判负的对局，导致展示值偏高。
在结算路径中补充掉线判负的扣减分支。

DoD:
- L1  (cargo check --tests)     ✅ 0 error
- L1.1 (cargo test --lib)       ✅ passed
- L1.2                          N/A (单域变更)

Evidence:
- crates/player-service/src/service.rs:412
- test: player_wins_le_total_excludes_forfeit
```

### 反例

- ❌ `git commit -m "fix"` —— 空标题
- ❌ `git commit -m "update"` —— 无 type 无 scope
- ❌ 标题超 50 字符
- ❌ 缺 DoD 段 / Evidence 段

---

## 4. 提交前检查

```bash
# 临时文件检查
pwsh scripts/pre-commit-tmp-check.ps1

# 清理临时文件
pwsh scripts/cleanup-tmp-files.ps1

# 确认无 untracked 残留
git status
```

**临时 log / `.txt` / `.tmp_search*` 不得进入 commit。** merge 前 `git status` 应为 0 untracked（`.gitignore` 未列的临时文件除外）。

---

## 5. 代码规范

| 项 | 配置 |
|---|---|
| 格式化 | `rustfmt`（基线见 `chore/rustfmt-baseline` 分支） |
| Clippy | `clippy.toml` |
| 依赖审计 | `deny.toml` + `cargo deny` |
| 编码规范 | `RGS-IMPL-002_PG_编码规范` |
| SAST | `RGS-IMPL-003` |
| 代码审查 | `RGS-IMPL-004` |
| Markdown | `.markdownlint-cli2.jsonc` |

---

## 6. 文档治理约束

这些是仓库级的强约束，违反会造成治理问题：

| 约束 | 说明 |
|---|---|
| **缺标比错标安全** | 拿不准时显式列"已知缺口"，不假装覆盖 |
| **引用必须可验证** | 所有 commit SHA / file:line / 时间戳必须能独立 `git log` / 读文件验证 |
| **禁回溯叙事** | 禁止"per X 历史形态""原本是""升版前"等无 git 证据的表述 |
| **凭据不外泄** | 禁止打印 env 值、`.env` 内容；只可引用变量直接使用 |
| **不改写历史** | 不 amend / rebase / filter-branch 改写已推送历史 |

### Shell 约束（Windows 环境）

| 项 | 做法 |
|---|---|
| 解释器 | PowerShell，不混 bash/sh |
| 逻辑连接 | 不用 `&&`，用 `;` + 显式 `$ErrorActionPreference` |
| 命令 | `Get-ChildItem` / `Select-Object` / `Select-String` / `Measure-Object` |
| 原生程序 | 检查 `$LASTEXITCODE` 或设 `$PSNativeCommandUseErrorActionPreference` |
| 读文件 | `Get-Content -Encoding UTF8` |
| 多语句脚本 | 开头 `$ErrorActionPreference = 'Stop'` |

---

## 7. 提交 checklist

提交前：

- [ ] L1 必跑通过（所有 commit）
- [ ] L1.1 已跑（域变更 / main 分支）
- [ ] L1.2 已跑（跨域 saga / 平台层 / 迁移）
- [ ] commit 符合模板（type / scope / DoD / Evidence）
- [ ] 无临时文件进入暂存区
- [ ] 未打印任何凭据
- [ ] 文档同步更新（如涉及契约或设计变更）
- [ ] 契约变更有对应的设计文档更新

跨域契约、数据库 schema、设计决策的变更**不能只改代码**——必须同步更新对应的 REQ / BAS / DTL 文档与可追溯性矩阵。
