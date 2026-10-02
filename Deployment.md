# 部署

## 1. 环境形态

| 环境 | 编排 | 用途 |
|---|---|---|
| 本地 dev | docker compose（dev profile） | 单机开发与调试 |
| 集成 / 测试 | k3s | 端到端验证、mTLS 真实链路 |
| 生产 | k3s | 正式服务 |

仓库内相关文件：

```
docker/
├── compose/
│   ├── docker-compose.yml          # dev profile：6 库 + 5 域
│   ├── .env.compose.example
│   └── README.md
└── observability/
    └── docker-observability.yml    # Prometheus + Grafana + OTel

k3s-deploy/
├── deploy.sh
├── Dockerfile
├── docker-compose.yml
├── DEPLOY_STATUS.md
└── bin/                            # 域二进制

Dockerfile                          # 主服务镜像
Dockerfile.admin-service            # admin 域镜像
```

---

## 2. 本地 dev

```bash
docker compose --profile dev -f docker/compose/docker-compose.yml up -d
```

拉起 6 个 PostgreSQL 18.6 容器与 5 个域服务。端口映射见 [Getting Started](Getting-Started) §4。

**dev profile 的域服务用 `rust:1.98.1-slim` 挂载源码后在容器内 `cargo run --release`**，首次启动需要完整编译。这是刻意的取舍：用编译时间换取"改代码立即生效"，避免维护多套镜像。

生产形态使用预构建的 distroless 镜像。

---

## 3. k3s 部署

### 命名空间

服务的 K8s 资源集中在 `rust-game-server` 命名空间下。

### 部署流程

```bash
bash k3s-deploy/deploy.sh
```

部署状态见 `k3s-deploy/DEPLOY_STATUS.md`。

### 必备资源

| 资源 | 说明 |
|---|---|
| Namespace | `rust-game-server` |
| Secret | 各域 TLS 证书、数据库口令（由 OpenBao / ExternalSecret 同步） |
| ConfigMap | 服务配置、postgres 初始化脚本 |
| Deployment | 各域服务 |
| Service | 各域服务（mTLS gRPC 端口） |
| NetworkPolicy | 默认拒绝 + 按需放行 |
| ServiceMonitor | Prometheus 抓取目标 |
| HPA | 按 CPU / 自定义指标扩缩容 |

清单模板见 `RGS-DTL-002` 的 Helm chart 设计（Deployment / NetworkPolicy / ServiceMonitor / ExternalSecret 四模板）。

### 探针

使用 `grpc_health_probe` 在 mTLS 下探测 `grpc.health.v1.Health`，不使用 HTTP 探针或 TCP 探针。

> **历史坑**：HPA `minReplicas` 设置不当会引发启动风暴，表现为 SandboxChanged 频繁、容器在跑但 HTTP/gRPC 不响应。排查"服务无响应"类问题时，先看 pod 重启次数与 events，而不是直接怀疑二进制逻辑。

---

## 4. 集群自动化部署

集群清单 → 依赖图 → 幂等编排 → dry-run 与回滚，由 ARC-042（App 集群自动化部署脚本）覆盖。

| 文档 | 内容 |
|---|---|
| `RGS-REQ-027` | 需求定义：清单 Schema、依赖 DAG、编排状态机 |
| `RGS-BAS-024` | 基本设计：编排算法、CLI 工具、与功能挂载脚手架的强制联动 |
| `RGS-DTL-024` | 详细设计：含集群级排他约束 `uq_deploy_runs_cluster_running` |

**同一 `cluster_id` 同一时刻至多一个 RUNNING run** —— 排他约束在数据库层保证，而非应用层判断。

---

## 5. 每功能原子升级（PFAU）

PFAU（Per-Function Atomic Upgrade）支持**单个功能（域）独立升级**，不影响其他域。

- 控制面：`cluster-ops`（Active-Active 部署）
- 容错：all-reachable 策略，单实例不可达不阻断升级
- 查询阶段：`GetPFAUPhase` RPC

架构决定见 ADR-0051（中心事件管理与每功能原子升级）与 ADR-0052（Active-Active ClusterOpsService 与 all-reachable PFAU 容错哲学）。物理/接口设计见 `RGS-DTL-031`。

---

## 6. 部署区域

**单区域优先**（ADR-0033：部署区域方针，对应决议 TBD-007 / ISS-007）。

单区域 Multi-AZ 拓扑与故障切换见 `RGS-BAS-017` / `RGS-DTL-017`。

---

## 7. 部署检查表

部署前：

- [ ] 镜像已构建且标签为不可变（不用 `latest`）
- [ ] TLS Secret 已就位且未过期
- [ ] 数据库迁移已在部署前执行
- [ ] NetworkPolicy 已覆盖新增的出向依赖
- [ ] 资源 requests/limits 已设置
- [ ] 探针配置指向 gRPC 健康服务
- [ ] HPA `minReplicas` 合理（避免启动风暴）

部署后：

- [ ] `kubectl get pods` 全部 Running 且无频繁重启
- [ ] `pwsh scripts/e2e-smoke.ps1 -Json` 探针通过
- [ ] Grafana 服务总览指标正常上报
- [ ] Outbox 看板无异常积压
- [ ] 域间 mTLS 调用连通

---

## 8. 回滚

| 变更类型 | 回滚方式 |
|---|---|
| 域服务镜像 | 回滚 Deployment 到上一镜像标签 |
| 集群配置 | `deploy.sh` 编排支持回滚阶段 |
| 数据库迁移 | Expand-Contract 保证中间态兼容，Contract 阶段需独立回滚预案 |
| 插件 | 注册表禁用新版本，重新启用旧版本（见 [Plugin Function Plane](Plugin-Function-Plane)） |

数据库迁移的回滚尤其需要注意：Expand 阶段可回退，Contract 阶段（已删旧列）需要数据恢复手段而非反向迁移。
