# 快速开始

Windows 用户可以直接使用 [Windows 一键安装](Windows-Install)，Linux 用户使用 [Linux 一键安装](Linux-Install)；下面是不使用安装脚本的手动步骤。

## 远程服务器部署

如果服务要暴露到公网，建议使用 GitHub App 登录 + 私有仓库保险库模式，不要直接把本地模式开放到公网。完整的表单逐项说明见 [创建 GitHub App](GitHub-App)。

基本流程：

1. 准备独立子域名和 HTTPS 反向代理。
2. 创建一个有初始提交的私有保险库仓库。
3. 按 [创建 GitHub App](GitHub-App) 创建 App，只授予 Contents read/write 和 Metadata read-only，并关闭 Webhook。
4. 安装 App 到保险库仓库，把 App ID、Client ID、Client secret、Private key、slug 和 `SESSION_SECRET` 写入 `.env`。
5. 设置 `APP_ORIGIN`、`CLOUDVM_ALLOWED_GITHUB_USERS`，重启后在浏览器登录并解锁保险库。

## 环境要求

- Node.js 20 或更高版本。
- 能访问 Akamai / Linode API 与 Oracle Cloud API；网络受限时可以使用本地 SOCKS 代理。
- 运行时只使用一个依赖 `socks-proxy-agent`，用于连接 SOCKS 代理。

## 安装与启动

```powershell
node --version
npm install
npm start
```

默认打开地址：<http://127.0.0.1:4173>

开发时可以运行 `npm run dev`，服务会在代码变更后自动重启。

## 首次连接

1. 打开 <http://127.0.0.1:4173>。
2. 进入「连接与设置」。
3. 添加 Linode 或 Oracle Cloud 账户。
4. 需要时在同一个页面配置 SOCKS 代理并「测试代理」。

所有已添加的账户会同时工作，实例数据会合并展示。设置会立即生效，写入本机 `data/settings.json`，敏感字段加密保存，密钥在 `data/.key`。

### 连接 Linode

1. 打开 <https://cloud.linode.com/profile/tokens>，创建 Personal Access Token。
2. 至少授予 `Linodes` 的 Read / Write 权限；如需余额、流量和活动信息，再添加 `Account` 与 `Events` 的只读权限。
3. 回到控制台，点击「添加令牌」，粘贴令牌并保存。
4. 可以填写名称，便于区分生产、测试或不同账户。

完整的权限表和最小权限建议见 [Linode](Linode)。

### 连接 Oracle Cloud

OCI 不使用普通 Bearer Token，而是对每个请求做 RSA-SHA256 签名。需要准备：

- Tenancy OCID
- User OCID
- API 密钥指纹（Fingerprint）
- API 私钥（PEM）
- 区域标识符

进入「连接与设置」→「Oracle Cloud 账户」→「添加 OCI 账户」，填写上述信息后点击「验证并保存」。验证会实际调用 OCI Compute API 检查签名和读取权限。

完整的密钥创建步骤、IAM 策略和权限说明见 [Oracle Cloud](Oracle-Cloud)。

### 配置本地代理

在「连接与设置」的「本地 SOCKS 代理」中启用代理，填写地址后先点「测试代理」，确认能连通 Linode 与 OCI API 再保存。

```text
socks5h://127.0.0.1:7890     Clash 默认端口，DNS 也由代理解析
socks5h://127.0.0.1:1080     常见 SOCKS 端口
socks5h://127.0.0.1:10808    v2ray / sing-box 常见端口
```

也支持 `socks4://`、`socks4a://`、`socks5://`。代理只影响 Node 服务访问 Linode 与 OCI API 的流量，不会修改系统代理或浏览器设置。更多说明见 [使用指南](Usage)。

## 从 `.env` 导入旧令牌

如果之前把令牌放在 `.env` 的 `LINODE_API_TOKEN` 中，页面会把它作为回退凭据，并显示「从 .env 导入」按钮。导入后即可删除该环境变量，以后完全通过页面管理。

只有没有任何 Web 管理的令牌时，服务端才会使用 `LINODE_API_TOKEN` 回退值。

## 验证安装

```powershell
npm test
```

测试会使用内置模拟 Linode API、模拟 OCI API 和 SOCKS5 服务，不会访问真实账户。测试范围和项目结构见 [开发与测试](Development)。

## 下一步

- 了解 Linode 令牌权限、多账户和 IP 操作：[Linode](Linode)
- 了解 OCI 密钥、IAM、实例、监控与备份：[Oracle Cloud](Oracle-Cloud)
- 了解通用操作和代理配置：[使用指南](Usage)
- 遇到问题：[常见问题](FAQ)
