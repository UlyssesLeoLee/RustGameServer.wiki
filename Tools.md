# 工具

工具 crate 提供非业务能力：测试、证书签发、运维上报、资产分发。它们不承载业务规则，但被所有域间接依赖。

---

## 1. 工具 crate 一览

| crate | 用途 |
|---|---|
| `rgs-testkit` | 测试夹具、mTLS 测试通道、rustls provider 安装 |
| `rgs-certgen` | mTLS 证书签发 |
| `rgs-arc-olu` | OLU 运维负荷预算上报 |
| `rgs-overflow-alert` | 超限排队与邮件告警 |
| `rgs-asset-download` | 客户端资源分发下载 |
| `rgs-hello` | 最小连通性验证用示例服务 |
| `rgs-grpc-bridge`（`tools/`） | gRPC 桥接工具 |

---

## 2. rgs-testkit

测试基础设施的统一入口。

### 核心能力

- **测试夹具**：统一的 DB 连接、服务启动、清理流程
- **mTLS 测试通道**：在测试中建立带认证的 gRPC 客户端
- **rustls provider 自动安装**：通过 `#[ctor::ctor]` 在库加载时执行 `install_default()`

### 关键约束：拒绝通用 InMemory mock

`rgs-testkit/src/lib.rs` 中有明确的强约束段落——**不接受 InMemory mock 作为通用测试替身**。

| 应当 | 不应当 |
|---|---|
| 复用域内已有的 `InMemory*Repository`（单元测试） | 在 testkit 里造一个"通用内存实现" |
| 跨域场景用真实部署（compose / k3s） | 用 mock 模拟另一个域 |

原因：通用内存 mock 会与真实实现产生行为漂移——测试通过但线上失败，且这种漂移不会在测试中暴露。

**做选型前先读这个约束段**，历史上曾因未读而误判可用性并浪费约 20 分钟。

### rustls 加密提供者

`rustls` 0.23 默认 features 不带 crypto provider。testkit 通过 `#[ctor::ctor]` 自动安装 `ring` provider。

若缺少这一步，27 个测试会以 panic 失败在：

```
rustls-0.23.43/src/crypto/mod.rs:249
CryptoProvider::install_default required
```

---

## 3. rgs-certgen

签发 mTLS 证书。

```bash
cargo run -p rgs-certgen -- --help
```

配合 `scripts/extract-certs.sh` 从 K8s Secret 导出证书，构成完整的证书生命周期工具链：

```
  签发 (rgs-certgen)  →  分发 (K8s Secret / ExternalSecret)
       ↓
  装载 (shared-platform/src/tls.rs)
       ↓
  轮换 (shared-platform/src/cert_rotation.rs，运行时热加载)
```

生产环境的密钥管理由 **OpenBao** 承担（见 [Security](Security)），rgs-certgen 主要用于开发与非生产环境。

---

## 4. rgs-arc-olu

OLU（运维负荷预算）上报。

运维负荷预算是 ARC-026 引入的治理机制：为每个功能设定运维负荷上限，超限会触发评估。上报数据由 `cluster-ops` 的 `realm_lifecycle/olu_reporter.rs` 消费。

机制上对应"新增功能不能让运维负担无限增长"——新功能上线的同时要说明它增加了多少运维成本。

---

## 5. rgs-overflow-alert

超限排队与邮件告警。

对应需求：2026-08-27 提出的超限排队需求。能力：

- 检测服务过载
- 排队而非直接拒绝
- 邮件告警（`lettre` 0.11，SMTP over TLS）

告警是最后一道防线——正常情况下应通过扩容和限流避免过载，触发告警说明前面的防护没起作用。

---

## 6. rgs-asset-download

客户端资源分发下载。

ADR-0044 决定客户端资源分发**默认自托管开源方案**，本 crate 是该决定的实现载体。持有独立的数据库（`crates/rgs-asset-download/migrations/`）。

---

## 7. rgs-hello

最小连通性示例服务。用于验证：

- 工具链是否正常
- mTLS 链路是否打通
- 部署模板是否可用

网络连通性排查时的第一站——如果 hello 服务都不通，问题不在业务代码。

---

## 8. tools/ 目录

`tools/` 下是 workspace 之外（独立于 `crates/`）的辅助工具集合：

| 目录 | 用途 |
|---|---|
| `rgs-grpc-bridge` | gRPC 桥接（已纳入 workspace members） |
| `rgs-flash-mock` | 活动类功能的 mock 场景与回归测试 |
| `rgs-batch-backend` / `rgs-batch-console` | 批处理后端与控制台 |
| `gm-console` | GM 控制台前端 |
| `rgs-web` | Web 端 |
| `rgs-shanshuo-game` | 游戏侧工具 |
| `rgs-shim` / `rgs-shim-rust` | 垫片 |
| `db-seed` | 数据库种子数据 |
| `deploy` | 部署工具 |
| `sre-scripts` | SRE 运维脚本 |
| `h5_e2e` | H5 端到端测试 |
| `issue-create` | issue 工具 |

### 边缘层选型约定

`tools/gm-console/` 等前端产物的部署**默认使用 envoy**（独立 Deployment 模式 + ClusterIP Service，业务服务通过 `svc://` 引用），不使用 nginx，也不引入 istio sidecar 自动注入。

---

## 9. scripts/ 目录

仓库根 `scripts/` 下是 PowerShell / Bash / Python 混合的运维与治理脚本，按用途分组：

### 部署与验证

`deploy_dev_k3s.ps1` · `trigger-build-prod.ps1` · `e2e-smoke.ps1` / `.sh` · `regression-smoke.sh` · `test-integration.sh` · `coverage.ps1` / `.sh` · `test-evidence.ps1` · `mtls-health-probe.ps1` · `mtls-9domain-probe.ps1`

### 开发辅助

`worktree.ps1` · `wbs_create_worktree.ps1` · `wbs_list.ps1` · `wbs_merge.ps1` · `wbs_task_progress.ps1` · `db-connect-check.py` · `db-url.sh` · `sync-ports-env.ps1` · `port_forward_pg.ps1`

### 治理

`check-cross-references.py` · `check-docs-consistency.sh` · `verify_docs.py` · `gate_evidence_status.py` · `reqbas_audit.py` · `ddd-review-pre-audit.ps1` · `pre-commit-tmp-check.ps1` · `cleanup-tmp-files.ps1` · `verify_fail_closed.ps1` · `verify_probe_consistency.ps1`

### 证书与环境

`extract-certs.sh` · `generate_dev_passwords.ps1` · `run-sync-ports-as-admin.ps1` · `debug-add-52551-portproxy.ps1` · `cloudflare_r2_setup.sh` · `minio_docker_compose.yml`

---

## 10. 根目录配置

| 文件 | 用途 |
|---|---|
| `Cargo.toml` | workspace 定义（32 members），共享依赖版本 |
| `rust-toolchain.toml` | 工具链锁定 1.98.1 |
| `buf.yaml` | protobuf 工具配置 |
| `clippy.toml` | Clippy 配置 |
| `deny.toml` | `cargo deny` 依赖审计配置 |
| `audit.toml` | 审计配置 |
| `.gitmessage` | commit message 模板 |
| `.markdownlint-cli2.jsonc` | Markdown lint 配置 |
| `.env.example` | 环境变量模板 |
| `Dockerfile` / `Dockerfile.admin-service` | 镜像定义 |
| `.devcontainer/` | 开发容器配置 |
