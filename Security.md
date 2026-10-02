# 安全

## 1. 安全架构概览

| 层面 | 措施 |
|---|---|
| 传输 | 全链路 mTLS 双向认证，无明文通道 |
| 服务间授权 | RBAC 角色矩阵，Admin 域强制校验 |
| 密钥管理 | OpenBao（TBD-SEC-002 选型）+ 证书自动轮换 |
| 网络隔离 | Kubernetes NetworkPolicy，默认拒绝 |
| 边界防护 | OpenResty + Coraza + OWASP CRS（TBD-SEC-001 选型） |
| 供应链 | 依赖审计 + 漏洞扫描流水线 |
| 审计 | 管理动作全量留痕，启动增量校验 |

需求见 `RGS-REQ-010`（网络安全，新增 ARC-022），设计见 `RGS-BAS-006` / `RGS-DTL-006`。

---

## 2. mTLS

### 实现

| 项 | 选型 |
|---|---|
| TLS 库 | `rustls` 0.23 |
| 加密提供者 | `ring`（`aws-lc-rs` 为备选） |
| gRPC 集成 | `tonic` 0.12（features: `transport` / `tls` / `tls-roots`） |

`rustls` 0.23 默认 features **不包含** crypto provider，必须显式选择，否则运行时报 `CryptoProvider::install_default required`（`rustls-0.23.43/src/crypto/mod.rs:249`）。`rgs-testkit` 在加载时通过 `#[ctor::ctor]` 自动安装 `ring` provider。

### 为什么强制 mTLS

域间调用携带玩家身份与操作语义，鉴权必须在传输层完成。网络策略（NetworkPolicy）能防横向移动，但同 Pod 网络命名空间内的东西向流量仍需 mTLS 兜底。

### 双向校验

**客户端与服务端互相验证证书**。只做单向（服务端验证客户端）无法防止"持有有效客户端证书的被攻陷进程"横向移动。

---

## 3. 证书轮换

`shared-platform/src/cert_rotation.rs` 实现**运行时证书热轮换**：

- 证书到期前自动重新加载
- 无需重启进程
- 轮换失败时保留旧证书并告警，不中断服务

轮换的具体触发时机与提前量在运维规范中定义。证书签发工具见 [Tools](Tools) 的 `rgs-certgen`。

### 证书导出

从 K8s Secret 导出到本地：

```bash
bash scripts/extract-certs.sh
```

---

## 4. RBAC

RBAC 校验在 **gRPC handler 入口**执行，不下沉到 trait 层。

角色矩阵定义见 `RGS-SPEC-CROSS-007_5域RBAC角色矩阵`。`shared-platform/src/rbac.rs` 提供通用原语，各域定义自己的矩阵。

### 管理动作必须审计

Admin 域的所有管控动作同步写入审计日志。审计写入失败则管控动作失败（fail-closed）——没有审计的管控等于没有管控。

启动时对审计日志做**增量 verify**（最近 1000 条 / 24 小时），检测到真实篡改则拒绝启动。

详见 [Admin Domain](Admin-Domain)。

---

## 5. 网络隔离

### 分层

| 边界 | 措施 |
|---|---|
| 外部 → 边界 | DDoS 防护 + WAF（OpenResty + Coraza + OWASP CRS） |
| 边界 → 内部 | 零信任内部网络，无横向可达性假设 |
| 域 → 域 | NetworkPolicy 默认拒绝 + mTLS 双向认证 |
| Pod → DB | 每域独立数据库账号，仅授权本域库 |

### NetworkPolicy

K8s 侧采用**两段式 default-deny**：先全局拒绝所有流量，再按需放行。默认放行再逐条收紧的做法在实践中会留下遗漏。

NetworkPolicy 模板见 `RGS-DTL-002` 的 Helm chart 设计。

---

## 6. 密钥管理

**OpenBao**（TBD-SEC-002 选型）作为密钥管理中间件。

要点：

- 数据库口令、服务证书私钥不入代码库
- 通过 ExternalSecret 同步到 K8s
- 轮换有独立流程，不与代码发布耦合
- `.env` 文件仅限本地开发，且**不得**提交或打印其内容

> **凭据处理红线**：禁止在日志、终端输出、截图、提交信息中出现任何密钥值。需要引用变量时直接使用，不展开打印。

---

## 7. 认证后滥用与崩溃防护

认证通过不等于可以滥用。`RGS-BAS-006` §7A 定义了四类防护：

| 防护 | 应对 |
|---|---|
| 未信任输入解析安全 | 所有外部输入在解析层做长度/格式/边界校验 |
| 账号级限流 | 按账号维度的请求速率限制 |
| 游戏内资源配额 | 单玩家可持有的资源上限（防内存/DB 耗尽） |
| QUIC 地址验证 | 防止伪造源地址消耗服务端资源 |

限流算法与阈值（TBD-SEC-003）在详细设计阶段最终校准。

---

## 8. 供应链安全

| 环节 | 措施 |
|---|---|
| 依赖许可 | `cargo deny`（`deny.toml`）校验许可证与依赖来源 |
| 依赖漏洞 | 依赖扫描流水线 |
| 静态分析 | SAST 规范见 `RGS-IMPL-003` |
| 代码审查 | CR 规范见 `RGS-IMPL-004` |
| 构建产物 | 锁定工具链版本（`rust-toolchain.toml`） |

Rust 工具链锁定在 **1.98.1** 而非 1.98.0 —— 后者存在 vtable 误编译导致的未定义行为（issue 161441），属安全必修升级。

---

## 9. 安全事件响应

事件响应流程骨架见 `RGS-BAS-006` §安全事件响应。

核心原则：
- **密钥泄漏**：立即轮换而非删除，检查使用审计
- **服务被攻陷**：隔离 → 取证 → 重建，不原地清理
- **数据泄漏**：评估影响范围，通知合规
