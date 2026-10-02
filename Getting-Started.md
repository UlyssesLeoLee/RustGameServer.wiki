# 快速上手

## 1. 环境要求

| 依赖 | 版本 | 用途 |
|---|---|---|
| Rust | **1.98.1** | 由 `rust-toolchain.toml` 锁定，`cargo` 自动切换 |
| Docker | 24+ | 本地 6 库 + 域服务 |
| PostgreSQL | 18.6 | 由 docker compose 拉起，本地无需单独安装 |
| k3s | — | 集成测试 / 集群级验证（可选） |
| PowerShell 7 | — | 仓库内脚本以 `.ps1` 为主 |

> Rust 版本锁定在 1.98.1 而非 1.98.0：后者存在 trait object vtable 误编译导致的未定义行为（issue 161441），属安全必修升级。

---

## 2. 获取代码

```bash
git clone git@github.com:UlyssesLeoLee/RustGameServer.git
cd RustGameServer
```

环境变量从模板复制：

```bash
cp .env.example .env
```

> `.env` 含本地数据库口令等敏感值，**不要提交到版本库**，也不要在日志或截图中打印其内容。

---

## 3. 编译与测试

```bash
# L1：编译校验（默认推荐，60s 内出结果）
cargo check --tests

# L1.1：库单元测试
cargo test --lib

# 单域校验
cargo check -p player-service --tests
```

验证阶梯的完整定义（何时必须跑 L1.2 E2E）见 [Testing](Testing)。

---

## 4. 起本地环境

仓库提供 dev profile 的 docker compose，一次拉起 **6 个 PostgreSQL 容器 + 5 个域服务**：

```bash
docker compose --profile dev -f docker/compose/docker-compose.yml up -d
```

### 端口映射

**数据库**（容器内 5432）：

| 容器 | 主机端口 | 数据库名 |
|---|---|---|
| rgs-player-db | 15432 | player_db |
| rgs-economy-db | 15433 | economy_db |
| rgs-match-db | 15434 | match_db |
| rgs-social-db | 15435 | social_db |
| rgs-admin-db | 15436 | admin_db |
| rgs-cluster-ops-db | 15437 | cluster_ops_db |

**gRPC 服务**：

| 服务 | 端口 |
|---|---|
| player-service | 50051 |
| economy-service | 50052 |
| match-service | 50053 |
| social-service | 50054 |
| admin-service | 50055 |

所有端口均可通过 `.env` 中的 `*_PORT` 变量覆盖。

### compose 注意事项

- dev profile 下域服务镜像为 `rust:1.98.1-slim`，容器内执行 `cargo run --release -p <domain>`，即**首次启动需要完整编译**，耗时较长属预期行为
- 每个 DB 与每个域服务都有独立的数据卷 / cargo 缓存卷，互不干扰
- 域服务 `depends_on` 对应 DB 的 `service_healthy`，数据库健康检查通过后才启动

---

## 5. 端到端冒烟

```bash
# PowerShell
pwsh scripts/e2e-smoke.ps1 -Json

# Bash
bash scripts/e2e-smoke.sh
```

脚本执行 12 个探针并输出 JSON 结果。**排查 ST/集成失败时，先跑此脚本取基线**，对比新增失败项，避免把已知基础设施问题误判为代码缺陷。

mTLS 场景下的域级探针：

```bash
pwsh scripts/mtls-health-probe.ps1
pwsh scripts/mtls-9domain-probe.ps1
```

---

## 6. 可观测性栈（可选）

```bash
docker compose -f docker/observability/docker-observability.yml up -d
```

拉起 Prometheus + Grafana + OTel Collector，预置 `rgs-services-overview` 与 `rgs-outbox-overview` 两张看板，以及 outbox 告警规则。详见 [Observability](Observability)。

---

## 7. 证书签发

集成与生产环境需要 mTLS 证书。使用仓库内的 `rgs-certgen` 工具签发：

```bash
cargo run -p rgs-certgen -- --help
```

从 K8s Secret 导出证书的标准流程见 `scripts/extract-certs.sh`。详见 [Security](Security)。

---

## 8. 常见起步问题

**Q：容器内 cargo 编译特别慢？**
dev profile 是源码挂载 + 容器内编译的折中方案，用于避免维护多套镜像。生产形态使用 distroless 预构建镜像（见 [Deployment](Deployment)）。

**Q：域服务启动即 CrashLoopBackOff？**
优先怀疑数据库未就绪或账号未创建，而不是服务二进制问题。核对 `docker compose logs <db>` 与 `initdb.sql` 中的 `CREATE USER` / `GRANT` 是否齐备。

**Q：`cargo check` 卡在编译锁上？**
多个 worktree 并行编译会争抢 build dir 锁。为每个 worktree 设置独立的 `CARGO_TARGET_DIR`（见 [Contributing](Contributing)）。

**Q：想单独跑一个域，不起全套？**
```bash
docker compose --profile dev -f docker/compose/docker-compose.yml up -d player-db
cargo run -p player-service
```

---

## 9. 下一步

- 理解整体设计 → [Architecture](Architecture)
- 了解各域边界与职责 → [Domains](Domains)
- 提交代码前必读 → [Contributing](Contributing)
