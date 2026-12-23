# GitHub Enterprise Server (GHES) 架构、License 管理、多 Azure 订阅计费与 EMU SSO 指南

本文档梳理了 **GitHub Enterprise Server (GHES)** 的核心组件、高可用（HA）架构与部署实践、**License 管理与同步机制**、如何通过 **Cost Center** 将不同 Organization 关联到不同 **Azure Subscription** 进行分账计费，以及 **EMU（Enterprise Managed Users）关联 SSO（OIDC 与 SAML）** 的配置方法、差异与权限要求。

---

## 1. GHES 高可用架构、核心组件与创建文档

### 1.1 支持的安装与部署途径

根据 GitHub Enterprise Server 3.23 官方文档，GHES 作为官方打包的**一体化虚拟设备（Virtual Appliance）**支持以下标准平台：

- **公有云**：Microsoft Azure、Amazon Web Services (AWS)、Google Cloud Platform (GCP)
- **本地虚拟化**：VMware ESXi / vSphere、Microsoft Hyper-V、OpenStack KVM
- **混合云 / 边缘**：Azure Local（**GitHub Enterprise Local on Azure Local** 已 GA）

### 1.2 核心组件与 PaaS 兼容性

单机基础部署只需**一台 VM（系统盘 + 独立数据盘）**，所有核心服务均内置于官方镜像中：

| 层次 | 内置核心组件 | 说明 |
| --- | --- | --- |
| **接入与 Web/API 层** | HAProxy / NGINX、Web & REST/GraphQL API、Management Console（`:8443`） | 处理 HTTPS/SSH 流量与初始化/运维管理 |
| **Git 与任务层** | Git 存储服务（Spokes）、后台作业队列 | 托管仓库数据与异步任务 |
| **数据与搜索层** | **MySQL**（元数据）、**Redis**（缓存与队列）、**Elasticsearch**（搜索） | 持久化数据统一存于附加数据盘（`/data/user`） |

**关于云 PaaS 服务替换：**
- **核心数据库（MySQL）、缓存（Redis）、搜索（Elasticsearch）不支持替换为外部 PaaS**（如 Azure Database for MySQL、Azure Cache for Redis），必须使用镜像内置组件。
- **可对接 / 需使用外部 PaaS 的场景**：
  - 启用 **GitHub Actions** 或 **GitHub Packages** 时，需配置外部对象存储（如 **Azure Blob Storage** 或 S3 兼容存储）。
  - 认证方式默认支持 **Built-in authentication（内置认证，无需 Entra ID）**，也可按需对接 **Microsoft Entra ID（SAML/LDAP）**、Okta、AD FS、SMTP、Syslog/监控转发以及独立备份主机（GHES Backup Utilities）。

### 1.3 三种初始化安装类型对比

首次访问管理控制台（`https://<hostname>:8443/setup`）上传 License 并设置管理台密码后，可选择三种安装类型：

| 安装类型 | 适用场景 | 说明 |
| --- | --- | --- |
| **Set up a new instance** | 单机部署、HA 主节点（Primary）、集群新节点 | 从零初始化全新实例 |
| **Restore from a backup** | 迁移、灾备恢复 | 从 GHES Backup Utilities 备份恢复配置与数据 |
| **Create a replica node** | HA 备节点（Passive）、Geo-replication、Repository cache | 加入已有主节点进行数据复制 |

### 1.4 高可用（HA）架构与数据同步机制

GHES 原生支持 **Active/Passive（主备热备）** 高可用架构（亦可结合多地域 Geo-replication 分担只读流量）：

```mermaid
flowchart LR
    LB["DNS / Load Balancer"] --> Primary["GHES Primary (Active)<br/>Web / Git / MySQL / Redis / ES"]
    Primary -- "WireGuard VPN (UDP 1194)<br/>近实时异步复制" --> Replica["GHES Replica (Passive)<br/>MySQL / Redis / ES / Git / Files"]
    Primary -. "定期快照备份" .-> Backup["GHES Backup Utilities<br/>(独立备份主机)"]
```

- **加密传输通道**：主备节点间通过 **WireGuard VPN 隧道**（默认 UDP `1194`）进行点对点加密通信。
- **各组件同步机制（近实时异步）**：
  - **MySQL / Redis / Elasticsearch**：通过各自原生主从复制机制持续同步到备节点。
  - **Git 仓库数据**：通过 GHES 内置 Git 复制机制在推送或变更后同步。
  - **Pages、附件与配置**：通过内部文件与配置同步服务复制到备节点。
- **运维与故障切换要点**：
  - 正常同步延迟为秒级，可通过 `ghe-repl-status` 查看各服务复制健康状态与延迟。
  - **不支持自动故障转移**（避免脑裂）：主节点故障后需人工确认并执行 `ghe-repl-promote` 提升备节点，随后将 DNS / 负载均衡切换至新主节点。
  - **HA 不能替代备份**：误删仓库或数据会同步到备节点，生产环境仍需配合 **GHES Backup Utilities** 做离线快照备份。

### 1.5 Azure 部署与初始化步骤（参考）

1. **规格与磁盘（最小试用/演示配置）**：
   - 计算：4 x86-64 vCPU、32 GiB RAM（如 `Standard_E4as_v5`）
   - 镜像：`GitHub:GitHub-Enterprise:github-enterprise-gen2:3.23.0`（x64 Gen 2）
   - 存储：系统盘 ≥ 400 GB + 独立数据盘 ≥ 500 GB（Premium SSD，数据盘开启 `ReadWrite` 缓存）
2. **网络安全组（NSG）**：
   - 放行 TCP `443`（HTTPS 应用访问）与 TCP `8443`（Management Console，建议仅对管理员源 IP 放行）。
   - 注意：如果客户端启用了 **Microsoft Entra Global Secure Access (Private Access)** 或企业代理，Azure NSG 看到的入站源 IP 是**连接器/出口网关的公网 IP**，而非本机直连 IP 或客户端合成 DNS IP（如 `6.6.4.x`）。
3. **初始化配置**：
   - 浏览器打开 `https://<hostname>:8443/setup` → 上传 `.ghl` License 文件并设置管理台密码 → 选择 **Set up a new instance** → 检查 Hostname 与认证方式后点击 **Save settings** → 等待配置生效并创建首个站点管理员账号。

### 1.6 官方参考文档

- [Installing GitHub Enterprise Server on Azure (3.23)](https://docs.github.com/en/enterprise-server@3.23/admin/installing-your-enterprise-server/installing-github-enterprise-server-on-azure)
- [Setting up a GitHub Enterprise Server instance (3.23)](https://docs.github.com/en/enterprise-server@3.23/admin/installing-your-enterprise-server/setting-up-a-github-enterprise-server-instance)
- [Network ports for GitHub Enterprise Server (3.23)](https://docs.github.com/en/enterprise-server@3.23/admin/configuring-settings/configuring-network-settings/network-ports)
- [Configuring backups on your instance (3.23)](https://docs.github.com/en/enterprise-server@3.23/admin/backing-up-and-restoring-your-instance/configuring-backups-on-your-instance)

---

## 2. GHES License 管理

### 2.1 唯一用户授权模型（Unique-user Licensing）

GitHub Enterprise 采用**唯一用户（Unique-user）**授权模型：
- 购买 GitHub Enterprise 计划后，可同时使用 **GitHub Enterprise Cloud (GHEC)** 和 **GitHub Enterprise Server (GHES)**。
- 无论同一用户在 GHEC 上加入多少个 Organization，或在多少台 GHES 实例上拥有账号，只要完成 License 使用量同步，GitHub 会按**邮箱地址自动去重**，仅消耗 **1 个席位**（同样适用于 GitHub Advanced Security）。

### 2.2 两种授权模式对比

| 维度 | Usage-based / Metered（按量计费） | Volume / Subscription（批量/订阅制，GHE Unified） |
| --- | --- | --- |
| **定位** | 云优先，Cloud 用户自动获得 Server 使用权 | 一份席位同时覆盖 Cloud 与 Server（混合/纯云/纯本地） |
| **开通方式** | 自助开通 | 通过 GitHub Sales 手动配置 |
| **GHES License 获取** | 管理员自助生成（席位数取生成时 Cloud 已消耗席位，查看 `Billing & Licensing > Licensing`） | Enterprise Owner 在门户直接下载 |
| **License 有效期** | 12 个月 | 与批量订阅合同期限一致 |
| **版本与依赖** | 需 GHES 3.13+ 且启用 **GitHub Connect** | 无特定版本要求 |
| **计费方式** | 按月活用户计费；纯 Server 用户经 GitHub Connect 同步去重后计入 Metered 账单 | 按采购的固定席位数量计费 |

### 2.3 License 文件（`.ghl`）生命周期管理

- **首次启用与更新**：在 Management Console（`:8443`）上传 `.ghl` 文件解锁实例；续期或扩容时下载新 `.ghl` 文件重新上传即可。
- **过期影响**：License 过期后将无法通过浏览器或 Git 访问 GHES，但仍可使用命令行工具（CLI）备份全部数据。

### 2.4 License 使用量同步（GHES → GHEC）

为了在 GHEC 统一查看全局席位消耗并实现跨部署去重，需同步 GHES 的用户使用量（仅传输用户 ID 与邮箱地址）：

1. **自动同步（推荐，基于 GitHub Connect）**：
   - 在 GHES 中启用 **GitHub Connect** 并开启自动用户 License 同步（默认每周自动同步一次）。
   - 如需立即同步：登录 GHES → 右上角头像 → **Enterprise settings** → **Settings** → **License** → 在 **License sync** 下点击 **Sync now**。
2. **手动同步（离线/隔离网络适用）**：
   - 在 GHES 的 `Enterprise settings → Settings → License` 导出使用量 JSON 文件，手动上传至 GHEC 企业账户的 License 页面完成核对与去重。

**官方参考文档：**
- [Combined GitHub Enterprise cloud and server use](https://docs.github.com/en/enterprise-server@3.23/billing/concepts/enterprise-billing/combined-enterprise-use)
- [License files for GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@3.23/billing/concepts/enterprise-billing/ghes-license-files)
- [Syncing license usage from GitHub Enterprise Server to Cloud](https://docs.github.com/en/enterprise-server@3.23/billing/how-tos/manage-server-licenses/sync-license-usage)

---

## 3. 通过 Cost Center 将不同 Organization 关联到不同的 Azure Subscription 计费

在 GitHub Enhanced Billing Platform 中，**Cost Center（成本中心）**支持按业务单元/部门归集费用，并为每个 Cost Center 绑定独立的 **Azure Subscription**，从而实现“同一 Enterprise 下，不同 Organization 分别向不同 Azure 订阅出账”。

```mermaid
flowchart TB
    Ent["GitHub Enterprise<br/>(默认 Azure Subscription A)"]
    Ent --> CC1["Cost Center: BU-1<br/>绑定 Azure Subscription B"]
    Ent --> CC2["Cost Center: BU-2<br/>绑定 Azure Subscription C"]
    Ent --> Unassigned["未分配资源 (Enterprise Only)<br/>计入默认 Azure Subscription A"]
    CC1 --> Org1["Organization 1<br/>(+ 对应 Users / Enterprise Teams / Repos)"]
    CC2 --> Org2["Organization 2<br/>(+ 对应 Users / Enterprise Teams / Repos)"]
```

### 3.1 前置条件

1. **计费模式**：Cost Center **仅适用于 Metered（按量计费）**，不适用于 Volume / Subscription 预付协议。
2. **权限要求**：
   - GitHub 侧：**Enterprise Owner** 或 **Billing Manager**（Organization Owner 仅能管理本 Org 内资源）。
   - Azure 侧：具备目标 **Azure Subscription 的 Owner 权限**，且能完成 Microsoft Entra ID 租户级管理员同意（Admin Consent）。

### 3.2 操作步骤

#### 步骤 1：为 Enterprise 连接默认 Azure 订阅
1. 进入 GitHub Enterprise 页面 → 顶部点击 **Billing & licensing** → **Payment information**。
2. 在页面底部 **Metered billing via Azure** 右侧点击 **Add Azure Subscription**。
3. 登录 Microsoft 账号，确认授权提示（点击 **Accept**）。
4. 在 **Select a subscription** 中选择默认 Azure Subscription ID，勾选确认后点击 **Connect**。

#### 步骤 2：创建 Cost Center 并绑定独立 Azure 订阅与 Organization
1. 在 Enterprise 页面进入 **Billing & licensing** → **Cost centers** → 点击右上角 **New cost center**。
2. 在 **Name** 中输入成本中心名称（如 `BU-1`）。
3. 绑定该部门独立的 **Azure Subscription**（系统会校验所选 Azure ID 可用性）。
4. 在 **Resources** 区域选择要归属的 **Organization**（如需同时归集席位费用，建议一并关联对应的 **Enterprise Teams** 或 **Users**；混合归属的 Org 可改按单个 **Repository** 分配）。
5. 点击 **Create cost center**，生效后未来用量即自动归集并向该 Azure Subscription 计费。

#### 步骤 3：配置成本中心预算与告警（可选，推荐）
1. 进入 **Billing & licensing** → **Budgets and alerts** → 点击 **New budget**。
2. 选择预算类型（**AI credits budget** / **Product-level budget** / **SKU-level budget**），将 **Budget scope** 设为目标 Cost Center。
3. 设置月度金额，按需勾选 **Stop usage when budget limit is reached**（超限停用）以及 **75% / 90% / 100%** 邮件阈值告警。
4. 检查现有 Enterprise 级预算，避免全局预算过低提前截断单个 Cost Center 的额度（多级预算重叠时，**最严格的一条生效**）。

### 3.3 不同产品的费用归属规则（重要）

| 产品类别 | 具体产品 | 费用归属优先级与规则 |
| --- | --- | --- |
| **按用量计费（Usage-based）** | GitHub Actions、Codespaces、Packages、Git LFS | 归属到运行/存储所在的 **Repository 或 Organization** 对应的 Cost Center |
| **按席位计费（License-based）** | GitHub Enterprise、GitHub Copilot、GitHub Advanced Security | 优先级：**直接分配的 User > Enterprise Team > 授予 License 的 Organization** |
| **AI Credits** | Copilot cloud agent 等 | 优先级：**触发用量的 User > 授予其 Copilot License 的 Organization** |

> **多 Organization 成员注意事项：**
> - 若用户未直接分配到 Cost Center（也未通过 Enterprise Team 分配），且同时属于多个 Organization：
>   - **GitHub Enterprise / GHAS** 席位费用归属到其**最早加入的 Organization** 所在 Cost Center。
>   - **Copilot** 费用归属到授予其 Copilot License 的其中一个 Organization 所在 Cost Center。
> - **最佳实践**：为避免跨 Org 成员费用串账，推荐使用 **Enterprise Team** 绑定 Cost Center，团队成员变动时归属自动同步更新。

### 3.4 关键限制与运维注意点

- **数量上限**：每个 Enterprise 最多 **1,000** 个活跃 Cost Center；单个 Cost Center 最多 **25,000** 个资源；单次最多增删 **50** 个资源。
- **UI 专属限制**：Azure Subscription **只能通过 UI** 添加到 Cost Center 或从中移除，无法通过 REST API 绑定。
- **生效时间**：调整 Cost Center 成员、Org 或删除 Cost Center **仅影响未来产生的用量**，历史用量仍保留在原 Cost Center 账单中（详细报表可通过 `cost_center_name` 列核对）。
- **预算粒度**：同一 Cost Center 内无法给不同团队设置独立预算；如需独立预算，可拆分为多个 Cost Center（多个 Cost Center 允许共享同一个 Azure Subscription）。
- **未分配资源**：未加入任何 Cost Center 的资源会标记为 **Enterprise Only**，并计入企业默认 Azure Subscription。

**官方参考文档：**
- [Cost centers](https://docs.github.com/en/enterprise-cloud@latest/billing/concepts/cost-centers)
- [Controlling and tracking costs at scale](https://docs.github.com/en/enterprise-cloud@latest/billing/tutorials/control-costs-at-scale)
- [Cost center allocation for different products](https://docs.github.com/en/enterprise-cloud@latest/billing/reference/cost-center-allocation)
- [Connecting an Azure subscription](https://docs.github.com/en/enterprise-cloud@latest/billing/how-tos/set-up-payment/connect-azure-sub)

---

## 4. EMU（Enterprise Managed Users）关联 SSO：OIDC vs SAML

在 **GitHub Enterprise Cloud with Enterprise Managed Users (EMU)** 中，所有企业成员的账号生命周期与身份认证均由外部 IdP 统一管理。EMU 支持 **OIDC** 和 **SAML 2.0** 两种 SSO 协议（配置完 SSO 后，再启用 **SCIM** 进行用户与安全组同步）。

### 4.1 OIDC 与 SAML 核心差异对比

| 对比维度 | OIDC（OpenID Connect） | SAML 2.0 |
| --- | --- | --- |
| **支持的 IdP** | **仅支持 Microsoft Entra ID** | 支持 Entra ID、Okta、PingFederate 及任意符合 SAML 2.0 标准的 IdP |
| **条件访问策略（CAP）** | **原生支持 Entra ID Conditional Access Policy (CAP)**，可对 Web UI、IP 变更以及每次 PAT / SSH Key 认证校验 IP 条件 | **不支持** GitHub 侧实时校验 Entra ID CAP |
| **单 Entra 租户关联 Enterprise 数量** | **仅支持 1 个** EMU Enterprise（多 Enterprise 场景必须改用 SAML） | **支持关联多个** EMU Enterprise |
| **证书与配置维护** | 一键跳转授权安装，**证书由 GitHub 与 Entra ID 自动托管**，无需手动轮换 | 需在 IdP 侧创建应用并手动将 Sign-on URL、Issuer、PEM 公钥证书填入 GitHub，证书过期前需手动更新 |
| **登录发起方式** | 仅支持 SP-initiated（**不支持 IdP-initiated**） | 支持 SP-initiated 与 IdP-initiated |
| **自定义 Claims / 属性** | 不支持 | 支持按 SAML 规范配置属性映射 |
| **会话有效期控制** | 通过 Entra ID ID Token Lifetime Policy 控制（默认 1 小时） | 由 IdP SAML 会话及 GitHub SAML 会话策略控制 |
| **平滑迁移** | — | 已有 SAML EMU 可按官方路径平滑迁移至 OIDC（仅 Entra ID） |

> **选型建议**：使用 **Microsoft Entra ID** 且**单租户只对接 1 个 EMU Enterprise**、并希望使用 **Conditional Access Policy (CAP)** 与免证书维护时，优先选 **OIDC**；若使用 Okta / PingFederate / 其他 IdP，或**同一 Entra ID 租户需对接多个 EMU Enterprise**，则选择 **SAML**。

### 4.2 所需权限要求

| 侧别 | OIDC 所需权限 | SAML 所需权限 |
| --- | --- | --- |
| **GitHub 侧** | 必须使用 EMU 企业专属的 **Setup User（`@SHORT-CODE_admin`）** 登录配置 | 必须使用 EMU 企业专属的 **Setup User（`@SHORT-CODE_admin`）** 登录配置（启用后，SAML 证书更新可由任意 Enterprise Owner 操作） |
| **IdP 侧（Microsoft Entra ID）** | **Global Administrator（全局管理员）**（用于在跳转授权时代表整个组织 Consent 并安装 `GitHub Enterprise Managed User (OIDC)` 应用） | 租户应用管理权限（**Cloud Application Administrator**、**Application Administrator** 或 **Global Administrator**），用于从企业应用库添加并配置 `GitHub Enterprise Managed User` 应用及分配测试用户 |

### 4.3 配置方法简述

#### 方式 A：配置 OIDC（仅 Microsoft Entra ID）
1. 使用 Setup User（`@SHORT-CODE_admin`）登录 GitHub，进入 Enterprise 页面。
2. 顶部点击 **Identity provider** → **Single sign-on configuration**。
3. 在 **OIDC single sign-on** 下勾选 **Enable OIDC configuration**，点击 **Save**。
4. 页面自动跳转至 Entra ID，使用 **Global Administrator** 账号登录，勾选 **Consent on behalf of your organization** 并点击 **Accept** 完成应用安装。
5. 返回 GitHub 后，务必下载/保存 **Recovery codes**（防止 IdP 故障时锁死企业），然后点击 **Enable OIDC Authentication**。
6. 继续按指引配置 **SCIM Provisioning** 以同步用户与安全组。

#### 方式 B：配置 SAML 2.0（Entra ID / Okta / PingFederate / 通用 SAML 2.0）
1. **配置 IdP 侧**：
   - 在 IdP 中添加对应的 **GitHub Enterprise Managed User** 应用（如 Entra ID Marketplace 应用），按教程配置 SAML 2.0，并**至少分配 1 个测试用户**。
   - 记录 3 项关键信息：**IdP Sign-On URL（Login URL）**、**IdP Identifier URL（Issuer）**、**PEM 格式公钥签名证书（Public certificate）**。
2. **配置 GitHub 侧**：
   - 使用 Setup User（`@SHORT-CODE_admin`）登录 GitHub → Enterprise → **Identity provider** → **Single sign-on configuration** → 点击 **Add SAML configuration**。
   - 填入 **Sign on URL**、**Issuer**、**Public Certificate**，并选择与 IdP 一致的 **Signature Method** 和 **Digest Method**。
   - 点击 **Test SAML configuration**（通过 SP-initiated 测试后才可保存）→ 点击 **Save SAML settings**。
   - 下载并妥善保存 **Recovery codes**。
3. **启用 SCIM**：配置 **SCIM Provisioning**，将 IdP 用户与安全组同步至 GitHub EMU（组映射到 Organization Team / Enterprise Team）。

### 4.4 官方参考文档

- [About Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/identity-and-access-management/enterprise-managed-users)
- [Configuring OIDC for Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/configuring-authentication-for-enterprise-managed-users/configuring-oidc-for-enterprise-managed-users)
- [Configuring SAML single sign-on for Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/configuring-authentication-for-enterprise-managed-users/configuring-saml-single-sign-on-for-enterprise-managed-users)
- [About support for your IdP's Conditional Access Policy (CAP)](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/configuring-authentication-for-enterprise-managed-users/about-support-for-your-idps-conditional-access-policy)
- [Migrating from SAML to OIDC](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/reconfiguring-iam-for-enterprise-managed-users/migrating-from-saml-to-oidc)
- [Configuring SCIM provisioning for Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/configuring-scim-provisioning-for-users)
- [Managing team memberships with identity provider groups](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/managing-team-memberships-with-identity-provider-groups)
- [Microsoft Learn: Configure GitHub Enterprise Managed User (SAML) with Entra ID](https://learn.microsoft.com/en-us/entra/identity/saas-apps/github-enterprise-managed-user-tutorial)

