# FAQ

## 架构

**Q：为什么每个域要独立数据库？跨库查一下不行吗？**

可以技术上做到，但会破坏域边界。域独立库是本项目最重要的数据决策（ARC-008），收益是域可独立演进/扩容/分片，故障不扩散，数据所有权清晰。跨库查询的需求应该通过增加域间 gRPC 接口或事件订阅来满足，而不是穿透边界。详见 [Database](Database) §1。

**Q：域之间怎么保证数据一致？**

按需求性质分两类：需要立即结果的走同步 gRPC + Saga（跨域写）；只需最终一致的走 NATS 事件 + Outbox。Saga 遵循单一调解者原则，每步幂等 + 补偿。详见 [Messaging and Saga](Messaging-and-Saga)。

**Q：为什么事件总线用 NATS 而不是 Kafka？**

这是显式偏离参考设计的决策（ADR-0060）。游戏事件是低吞吐高扇出，不需要 Kafka 的持久日志与分区重放；NATS 运维成本显著更低，与 k3s 部署匹配。CDC 同理，Outbox 自研取代 Debezium（ADR-0061）。

**Q：为什么插件不用动态链接库？**

ADR-0020。动态链接库与主进程同地址空间，无法隔离崩溃、无法限制资源、绑定平台 ABI，且插件代码不完全可信的前提下无法做能力白名单。WASM 提供独立线性内存、fuel 计量、trap 捕获与跨平台可移植性。详见 [Plugin Function Plane](Plugin-Function-Plane) §2。

---

## 开发

**Q：`cargo check` 特别慢或者卡在编译锁上？**

多个 worktree 并行编译会争抢 build dir 锁。为每个 worktree 设独立的 `CARGO_TARGET_DIR`，并错峰启动。详见 [Contributing](Contributing) §2。

**Q：应该跑哪一级测试？**

L1（`cargo check --tests`）所有 commit 必跑；L1.1（`cargo test --lib`）域变更与 main 分支；L1.2（集成测试 + mTLS 业务跑通）跨域 saga、平台层、数据库迁移。完整对照表见 [Testing](Testing) §1。

**Q：能写个内存 mock 加速测试吗？**

`rgs-testkit` 明确不接受通用 InMemory mock。单元测试用域内已有的 `InMemory*Repository`；跨域场景用真实部署。内存 mock 会与真实实现行为漂移，测试通过但线上失败。详见 [Testing](Testing) §3。

**Q：Windows 上能跑吗？**

可以。仓库脚本以 PowerShell 为主。约束：不混 bash/sh、不用 `&&`、读文件加 `-Encoding UTF8`、多语句脚本开头设 `$ErrorActionPreference = 'Stop'`、检查 `$LASTEXITCODE`。详见 [Contributing](Contributing) §6。

**Q：Rust 版本能降吗？**

不能。锁定 1.98.1 而非 1.98.0 是因为后者存在 vtable 误编译导致的未定义行为（issue 161441），属安全必修升级。

---

## 运维

**Q：容器里的域服务为什么启动很慢？**

dev profile 挂载源码后在容器内 `cargo run --release`，首次启动需完整编译。这是刻意的取舍：换取"改代码立即生效"，避免维护多套镜像。生产用预构建 distroless 镜像。

**Q：服务 CrashLoopBackOff，先查什么？**

先查数据库是否就绪、账号是否创建，而不是直接怀疑二进制。核对 DB 容器日志与 `initdb.sql` 中的 `CREATE USER` / `GRANT`。

**Q：服务在跑但不响应请求？**

先看 pod 重启次数与 events。HPA `minReplicas` 设置不当会引发启动风暴，表现为 SandboxChanged 频繁、容器在跑但不响应——与"binary 逻辑有问题"的表象完全一致。排查前先跑 `pwsh scripts/e2e-smoke.ps1 -Json` 取 12 探针基线，确认是新增失败还是已知基础设施问题。

**Q：为什么不用 HTTP 探针？**

用 `grpc_health_probe` 在 mTLS 下探测 `grpc.health.v1.Health`。TCP 探针只能证明端口通，无法发现"进程活着但依赖不可用"。

**Q：Outbox 积压怎么办？**

先看 Grafana 的 `rgs-outbox-overview` 判断是 relay 故障还是下游不可用。积压持续增长会导致依赖事件的业务最终数据不一致，应视为需立即处理的告警。详见 [Observability](Observability) §4。

**Q：mTLS 报 `CryptoProvider::install_default required`？**

`rustls` 0.23 默认不带 crypto provider。确认 workspace 显式选了 `ring`，且 `rgs-testkit` 被加载（它通过 `#[ctor::ctor]` 自动 `install_default()`）。详见 [Security](Security) §2。

---

## 文档与治理

**Q：文档编号（RGS-REQ-006）和文件路径，哪个是引用基准？**

编号。文档间交叉引用一律用编号，不用文件路径。这样文件在 `docs/` 下重组、搬家、改名都不会产生死链。`docs/` 已在 2026-08-20 起重组为 25 个主题子目录，编号体系保持不变（目录编号有重号，以文档编号为唯一基准）。

**Q：需要更新文档吗？**

契约、数据库 schema、设计决策的变更**必须**同步更新文档。设计决策的变更要新增 ADR，不覆盖原 ADR（保留审计链）。仅代码实现细节的变更可不触发文档同步，但需在 commit 中说明。

**Q：文档还没批准，能基于它写代码吗？**

可以，但要注意：多数需求文档处于「待评审」状态。`RGS-REQ-013` 明确规定在其批准前，`RGS-REQ-006` ~ `012` 不得基准化。实现前确认目标文档的评审状态。

**Q：DDD Review 能跳过二审吗？**

不能。二审是打破自指闭环的机制，跳过会让材料失去独立校验。流程见 [Documentation System](Documentation-System) §7。

---

## 许可

**Q：可以商用吗？**

双许可结构。个人学习、内部评估、贡献代码等非商业场景适用 Apache-2.0。**商业性生产使用**（运营对外服务的游戏产品、作为 SaaS 提供、为第三方开发交付）需取得授权，适用 Apache-2.0 + 附加商业使用条款。

完整条款见仓库 [`LICENSE`](https://github.com/UlyssesLeoLee/RustGameServer/blob/main/LICENSE) 与 [`COMMERCIAL-LICENSE.md`](https://github.com/UlyssesLeoLee/RustGameServer/blob/main/COMMERCIAL-LICENSE.md)。

---

## 其他

**Q：wiki 内容多久更新一次？**

wiki 是面向阅读者的导航层，**不是进度的唯一事实来源**。架构决策与技术选型相对稳定；域实现进度、文档评审状态请以仓库实际代码与文档为准。

**Q：怎么贡献？**

见 [Contributing](Contributing)。核心是：确认文档编号 → 遵守验证阶梯 → 符合 commit 模板 → 同步文档。

**Q：有问题去哪里问？**

仓库 Issues。设计层面的问题建议先查 `docs/08-架构决策记录/`（ADR）——多数"为什么这么做"在 ADR 里有答案。
