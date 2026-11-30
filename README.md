# 本地化堡垒机架构设计

面向单机房、千台级服务器和一个业务 Kubernetes 集群的 JumpServer 替代方案。设计采用三节点 K3s 承载 Warpgate，统一 SSH 和 Kubernetes 运维入口，并将危险操作告警接入现有企业微信告警平台。

> **当前进度｜架构设计阶段**
>
> 已完成技术选型、部署拓扑、审计告警链路、分批迁移与回退设计。集群部署、功能开发、接口联调、压测和故障演练均待开展。千台级是目标纳管规模。

## 项目背景

现有 JumpServer 已承载日常运维。随着资产规模和审计需求增长，部分功能的使用体验与授权成本推动了这次替代评估。新平台首批覆盖 Linux SSH、SFTP 和一个业务 Kubernetes 集群，要求能够按个人追溯会话与操作，并让值班人员从企业微信告警跳转到审计记录。后续以现网实际使用的功能清单为准，逐项验证兼容性，再按业务组切换。

## 架构设计

```mermaid
flowchart LR
    Ops["运维人员"] --> Access["堡垒机 VIP<br/>Web · SSH · Kubernetes 代理"]
    Admin["平台管理员"] --> API["管理 VIP<br/>K3s API"]

    subgraph K3s["专用三节点 K3s 集群"]
        direction TB
        Control["3 个控制面节点<br/>内置 etcd · 同时承载工作负载"]
        Gateway["2 个 Warpgate Pod<br/>跨节点调度"]
        Collector["Vector 审计采集"]
        Alerts["风险规则与告警投递服务<br/>计划自研"]
        Gateway --> Collector --> Alerts
    end

    API --> Control
    Access --> Gateway
    Gateway --> Linux["Linux 服务器"]
    Gateway --> Business["业务 Kubernetes 集群"]
    Gateway --> Bao["OpenBao · 短期 SSH 证书"]
    Gateway --> PG[("共享 PostgreSQL")]
    Gateway --> Storage[("S3 兼容录像存储")]
    Linux -.-> Collector
    Business -.-> Collector
    Alerts --> WeCom["现有告警平台 API<br/>推送至企业微信"]
```

| 设计项 | 选择与理由 |
| --- | --- |
| 访问网关 | Warpgate 提供 SSH、Kubernetes 代理、会话录像和审批能力。复用其 OpenAPI 扩展资产同步和审批流程。Apache 2.0 源码便于维护自有扩展。设计参考 Warpgate `v0.30.4` 与 Helm Chart `0.2.0`，实施时重新核对安全修复和版本兼容性。 [上游仓库](https://github.com/warp-tech/warpgate) · [Chart 版本](https://github.com/warp-tech/warpgate/blob/v0.30.4/helm/warpgate/Chart.yaml) |
| 部署拓扑 | 三台服务器均运行 K3s 控制面和一个 etcd 成员，也承担应用调度。三成员 etcd 可容忍一台失效。专用集群与业务集群分开部署，使业务集群故障时仍可通过堡垒机访问宿主机和其他资产。 [K3s 高可用](https://docs.k3s.io/datastore/ha-embedded) |
| 接入与恢复 | 管理 API 和堡垒机使用不同内网入口。原生 SSH 走四层转发，Web 和 Kubernetes 代理验证长连接、TLS 和来源地址。为宿主机保留独立的管理网 SSH 或带外控制台，用于恢复堡垒机自身。 [Warpgate 集群](https://warpgate.null.page/clustering/) |
| 数据与录像 | Warpgate 双副本共用 PostgreSQL，录像存入 S3 兼容存储。优先复用已有高可用服务，数据库也可用 CloudNativePG 方案评估。数据库、入口和录像存储分别验证单点故障与恢复。 [Warpgate Helm](https://warpgate.null.page/getting-started-on-helm/) · [CloudNativePG 架构](https://cloudnative-pg.io/documentation/current/architecture/) |
| 身份与凭据 | 运维人员使用个人账号、MFA 和按资产授权。OpenBao 按目标账号签发短期 SSH 证书，目标主机信任对应 CA，证书标识可关联会话。授权到期与活跃会话终止分别验证。 [Warpgate SSH 认证](https://warpgate.null.page/targets/ssh/) · [OpenBao SSH 签名](https://openbao.org/docs/secrets/ssh/signed-ssh-certificates/) |

选型时参考了 Google BeyondCorp 的个人身份与访问策略、CyberArk 的凭据托管与轮换、阿里云堡垒机的运维审批与审计。Teleport 也纳入比较，其 Kubernetes 接入和短期身份能力值得参考，官方社区版二进制的企业免费使用条件需要单独评估。项目优先验证开源网关与内部系统的组合，再按实际需求补齐功能。 [Google BeyondCorp](https://cloud.google.com/beyondcorp) · [CyberArk 本地部署案例](https://www.cyberark.com/cs/leading-asia-pacific-region-pension-fund-transforms-operational-efficiency-and-protection-of-digital-assets-with-cyberark.pdf) · [阿里云控制策略](https://help.aliyun.com/zh/bh/bastionhost/user-guide/create-a-control-policy) · [Teleport 版本矩阵](https://goteleport.com/docs/feature-matrix/)

## 危险操作审计与企业微信告警

1. **采集。** Vector 采集网关日志，关键 Linux 主机补充 `sudo` 与 `auditd`，业务集群补充 API Server 审计。按来源保留会话标识、用户、操作对象和时间，支持从告警回查证据。 [Warpgate 日志转发](https://warpgate.null.page/log-forwarding/) · [Kubernetes 审计](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
2. **判定。** 风险规则按资产环境、操作、账号和审批状态匹配，例如停止生产关键服务、修改权限或变更高权限绑定。交互式 SSH 命令识别属于启发式检测。入口观察到命令时标记为「已检测」，目标端有证据时标记为「已执行」，存在策略拒绝记录时标记为「已阻断」。必须事前限制的操作由受限 `sudo`、审批后的固定作业或 Kubernetes RBAC 执行。 [Warpgate SSH 命令审计](https://warpgate.null.page/targets/ssh/)
3. **投递。** 规则命中后先持久化待投递记录，再经 HTTPS 调用现有告警平台。按 `event_id` 去重，遇到暂时失败退避重试，持续失败保留记录供补发。消息只包含脱敏摘要、状态和需登录的审计链接。真实 API 契约及重复投递行为待联调。 [Vector 投递保证](https://vector.dev/docs/architecture/guarantees/)

**告警样例（模拟）** 「高危操作请求｜生产｜运维用户 A｜应用服务器 A｜停止关键服务｜待核实执行结果｜查看审计」。

**Kubernetes 身份边界。** 试点按只读与 namespace 运维拆分入口和上游身份；网关审计记录个人用户，API Server 可能只看到网关使用的上游身份。如果生产验收要求 API Server 直接记录个人身份，再验证逐人上游身份或受限的服务端身份代理。重点测试跨 namespace、Secret 访问、`exec` 和 `port-forward` 权限。 [Warpgate Kubernetes 认证](https://warpgate.null.page/targets/kubernetes/) · [Kubernetes 身份代理](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/)

## 二次开发范围

| 能力 | 实施计划 |
| --- | --- |
| 资产同步 | 从现有 JumpServer 导出资产和授权元数据，通过 OpenAPI 导入并校验用户组与资源关系，支持差异预览、重复执行和失败重试。新旧网关使用各自的凭据。 |
| 告警和审计查询 | 计划以独立 Go 服务实现规则管理、待投递记录和企业微信适配，按会话串联用户、资产、命令、处置状态与录像。 |
| 企业功能补齐 | 针对现网的多级审批、细粒度文件传输控制、账号发现与轮换、报表及扩展协议逐项评估。需要修改网关时，维护小范围补丁，并用登录、授权、录像和审计用例验证升级。 |

## 实施路线与验收

| 阶段 | 计划与验收 |
| --- | --- |
| **1. 基础部署** | 搭建三节点 K3s、双副本 Warpgate，接入 PostgreSQL、录像桶和内部证书。验证 Pod 到目标网段的连通性、入口 TLS、录像归档和恢复。 |
| **2. 小范围试点** | 选 10–20 台非核心主机和一个业务集群测试 namespace。使用个人身份验证 SSH、SFTP、拒绝越权及回放；用无害测试规则验证企业微信收件、重复事件去重和超时补发。 |
| **3. 容量与故障演练** | 按不同协议的峰值并发、文件吞吐和每天录像量定容量。演练网关节点掉线、数据库切换、存储异常和备份恢复，记录新连接恢复时间与审计、录像实际损失。 |
| **4. 分批迁移** | 按业务组导入并复核权限。保留 JumpServer 旧入口和历史审计。若新入口出现访问、授权或审计问题，恢复该批用户旧入口及对应网络或 SSH 策略。逐批验收后回收旧凭据。 |

**高可用验收口径。** 单节点故障后，验证剩余节点能否接收新连接，分别记录已有会话中断和录像完整性。Warpgate 的 S3 录像会先写本地临时文件，会话结束时上传，因此节点突然故障可能影响尚未归档的录像。备份需覆盖 etcd 快照和 server token、数据库、录像及相关密钥，并在三节点集群之外保存恢复所需的副本。 [Warpgate 录像机制](https://warpgate.null.page/recordings/) · [K3s 备份与恢复](https://docs.k3s.io/datastore/backup-restore)
