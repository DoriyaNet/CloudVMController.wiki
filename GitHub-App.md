# 创建 GitHub App

CloudVMController 的 GitHub 保险库模式需要你自己创建一个 GitHub App。本文按 GitHub 的 **Create GitHub App** 页面逐项说明该填什么、该选什么，以及创建后如何把值填进 `.env`。

> 建议使用独立子域名，例如 `https://cloudvm.example.com`。OAuth 回调路径固定在域名根路径下，不要把控制台部署在 `https://example.com/cloudvm/` 这类子路径。

## 开始前准备

1. 准备一个可用的域名和 HTTPS 反向代理。GitHub 生产环境的回调地址必须是 HTTPS；仅本机测试可以使用 `http://127.0.0.1:4173`。
2. 准备一个**私有**仓库保存保险库，例如 `your-name/cloudvm-vault`。仓库必须有至少一个初始提交，否则 GitHub Contents API 无法创建文件。
3. 决定 GitHub App 的归属账号。建议 App 和私有保险库仓库放在同一个个人账号下；如果仓库属于组织，App 也需要能安装到该组织。
4. 确认 CloudVMController 的 `APP_ORIGIN` 已经确定为最终访问地址，例如 `https://cloudvm.example.com`。

## 1. 基本信息

打开 GitHub：**Settings → Developer settings → GitHub Apps → New GitHub App**。

| 字段 | 建议填写 | 说明 |
| --- | --- | --- |
| **GitHub App name** | `CloudVMController`，重名时加后缀，例如 `cloudvm-vault-yourname` | 只影响显示和自动生成的 slug；名字被占用时换一个即可 |
| **Description** | 可留空，或填 `Self-hosted CloudVMController vault` | 仅用于说明 |
| **Homepage URL** | `https://cloudvm.example.com` | 必填；没有域名时可以先填项目仓库地址 `https://github.com/DoriyaNet/CloudVMController` |

## 2. Identifying and authorizing users

这一组是 OAuth 登录配置。

| 字段 | 建议值 | 说明 |
| --- | --- | --- |
| **Redirect URI** | `https://cloudvm.example.com/api/auth/callback` | 点击 **Add redirect URI** 添加；必须和 `APP_ORIGIN` 完全对应，末尾不要加 `/` |
| **Allow wildcard matching** | 不勾选 | 使用固定回调地址更安全 |
| **Expire user authorization tokens** | 保持勾选 | 服务端支持 refresh token；勾选后访问令牌会过期并可刷新 |
| **Request user authorization (OAuth) during installation** | 不勾选 | CloudVMController 使用独立的登录入口，不需要在安装 App 时顺便请求用户授权 |
| **Enable Device Flow** | 不勾选 | 本项目不使用 Device Flow |

本地测试时，回调地址可改为：

```text
http://127.0.0.1:4173/api/auth/callback
```

## 3. Post installation

| 字段 | 建议值 | 说明 |
| --- | --- | --- |
| **Setup URL** | `https://cloudvm.example.com/api/github/setup` | 安装 App 后回到服务端完成校验 |
| **Redirect on update** | **不勾选** | 当前服务端的 `/api/github/setup` 需要安装流程携带的 `state`；GitHub 的仓库变更更新回调通常不会带同样的 state，勾选后可能显示 `invalid_install_state` |

安装 App 的首次回调不依赖这个勾选项，所以保持不勾选仍然可以正常完成首次安装。

本地测试时：

```text
http://127.0.0.1:4173/api/github/setup
```

## 4. Webhook

| 字段 | 建议值 |
| --- | --- |
| **Active** | **取消勾选** |
| **Webhook URL** | 留空 |
| **Secret** | 留空 |

CloudVMController 不接收 GitHub Webhook，也不需要事件通知。开启 Webhook 只会增加配置项和故障点。

## 5. Permissions

只授予保险库读写所需的最小权限。

### Repository permissions

| 权限 | 设置 | 用途 |
| --- | --- | --- |
| **Contents** | **Read and write** | 读取、创建和更新私有仓库中的 `.cloudvm/vault.json` |
| **Metadata** | **Read-only** | GitHub 要求的仓库元数据读取权限，保持只读即可 |

以下权限都不要授予：

- Actions
- Administration
- Checks
- Codespaces
- Commit statuses
- Deployments
- Issues
- Pull requests
- Secrets
- Variables
- Webhooks

### Organization permissions

不需要任何组织权限，全部保持 **No access**。

### Account permissions

不需要额外账户权限，全部保持 **No access**。本项目只使用 GitHub 登录用户的公开资料，不读取私有邮箱。

### Enterprise permissions

如果页面出现 Enterprise permissions，也保持 **No access**。

## 6. Subscribe to events

不需要订阅任何事件。Webhook 取消勾选后这一组通常不会要求填写；如果仍然显示，全部不勾选即可。

## 7. Where can this GitHub App be installed?

| 选项 | 什么时候选 |
| --- | --- |
| **Only on this account** | 推荐。自建、单人使用，App 和私有保险库都在你自己的账号下 |
| **Any account** | 只有你确实要发布 App、让其他用户或组织安装时才选；会扩大可安装范围 |

这个选项控制的是“谁可以安装 App”，不是仓库权限。它不能替代上面的 Contents 权限配置。

如果私有保险库仓库属于组织，而 App 创建在个人账号下，通常需要选择 **Any account** 并让组织管理员安装；更简单的做法是把 App 创建在组织下，再选 **Only on this account**。

## 8. 创建后要记录哪些值

点击 **Create GitHub App** 后进入 App 设置页。以下值分别对应 `.env`：

| GitHub 页面上的值 | 环境变量 | 在哪里找 |
| --- | --- | --- |
| **App ID** | `GITHUB_APP_ID` | App 设置页顶部 |
| **Client ID** | `GITHUB_APP_CLIENT_ID` | App 设置页的 **About** 区域 |
| **Client secret** | `GITHUB_APP_CLIENT_SECRET` | **Client secrets → Generate a new client secret**，生成后只显示一次 |
| **Private key** | `GITHUB_APP_PRIVATE_KEY` | **Private keys → Generate a private key**，下载 `.private-key.pem` 文件 |
| **App slug** | `GITHUB_APP_SLUG` | 点击 **Public page**，地址形如 `https://github.com/apps/<slug>`，取最后的 `<slug>` |

注意：

- App ID 和 Client ID 不是秘密，可以放在配置里；**Client secret 和 Private key 必须保密**。
- Client secret 和 Private key 是两个不同的东西，不能互相替代。
- Private key 下载后请妥善保存；丢失后可以在 GitHub 重新生成，并同步更新 `.env`。
- 如果 Public page 的 slug 与 App 名称不同，以 URL 中的 slug 为准。填错会导致“安装 App”链接 404。

## 9. 把 App 安装到私有保险库仓库

1. 在 App 设置页点击 **Install App**。
2. 选择 App 所属账号（或组织）。
3. 选择 **Only select repositories**。
4. 只勾选你准备用于保险库的私有仓库，例如 `cloudvm-vault`。
5. 点击 Install。
6. 如果之后增加了新的保险库仓库，需要在 GitHub 的 App 安装设置中把它加入可访问仓库列表。

不要把 App 安装到“所有仓库”。CloudVMController 也只会选择私有仓库作为保险库。

## 10. 填入 `.env`

推荐直接运行 `cloudvm`，进入 **环境变量管理 → GitHub 鉴权与保险库**，逐项选择并填写。也可以使用命令：

```bash
cloudvm env set CLOUDVM_AUTH_MODE=github
cloudvm env set GITHUB_APP_ID=123456
cloudvm env set GITHUB_APP_CLIENT_ID=Iv1.xxxxxxxx
cloudvm env set GITHUB_APP_CLIENT_SECRET=xxxxxxxx
cloudvm env set GITHUB_APP_PRIVATE_KEY=@/path/to/private-key.pem
cloudvm env set GITHUB_APP_SLUG=cloudvm-vault-yourname
cloudvm env set SESSION_SECRET="$(openssl rand -base64 48)"
cloudvm env set APP_ORIGIN=https://cloudvm.example.com
cloudvm env set CLOUDVM_ALLOWED_GITHUB_USERS=your-github-login
```

完整变量说明：

| 变量 | 是否必需 | 填什么 |
| --- | --- | --- |
| `CLOUDVM_AUTH_MODE` | 推荐 | `github` |
| `GITHUB_APP_ID` | 必需 | App ID |
| `GITHUB_APP_CLIENT_ID` | 必需 | Client ID |
| `GITHUB_APP_CLIENT_SECRET` | 必需 | 生成的 Client secret |
| `GITHUB_APP_PRIVATE_KEY` | 必需 | PEM 私钥；推荐用 `@/path/to/private-key.pem`，菜单里选“从文件读取” |
| `GITHUB_APP_SLUG` | 必需 | Public page URL 里的 slug |
| `SESSION_SECRET` | 必需 | 至少 32 字节的随机值；`openssl rand -base64 48` |
| `APP_ORIGIN` | 推荐 | 最终 HTTPS 地址，例如 `https://cloudvm.example.com`，不要带路径 |
| `CLOUDVM_ALLOWED_GITHUB_USERS` | 必需（或改用 IDs / 显式多用户开关） | 允许登录的 GitHub 用户名，逗号分隔 |
| `CLOUDVM_ALLOWED_GITHUB_IDS` | 可选 | GitHub 数字用户 ID，逗号分隔 |
| `CLOUDVM_ALLOW_ANY_GITHUB_USER` | 可选 | 只有确实要多用户时才设为 `1`；默认不要设置 |
| `CLOUDVM_TRUST_PROXY` | 反向代理时推荐 | `1`，信任本地反向代理的 `X-Forwarded-*` 请求头 |
| `CLOUDVM_SECURE_COOKIES` | 可选 | 当 TLS 在 Node 之前终止且 `APP_ORIGIN` 不是 HTTPS 时设为 `1`；通常设置 HTTPS 的 `APP_ORIGIN` 即可 |

修改后重启：

```bash
cloudvm restart
```

## 11. 反向代理示例

推荐让 Node 继续监听 `127.0.0.1:4173`，由 Nginx 终止 HTTPS：

```nginx
server {
    listen 443 ssl http2;
    server_name cloudvm.example.com;

    location / {
        proxy_pass http://127.0.0.1:4173;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

对应的 `.env`：

```dotenv
HOST=127.0.0.1
PORT=4173
APP_ORIGIN=https://cloudvm.example.com
CLOUDVM_TRUST_PROXY=1
```

不要用 `https://cloudvm.example.com/cloudvm/` 这类子路径作为 `APP_ORIGIN`；GitHub 回调固定为根域的 `/api/auth/callback`。

## 12. 验证流程

1. 重启 `cloudvm`。
2. 打开 `https://cloudvm.example.com`。
3. 点击 GitHub 登录，确认账号在白名单内。
4. 点击安装 App，选择之前准备的私有保险库仓库。
5. 回到控制台，设置保险库密码并创建或解锁保险库。
6. 在设置页添加 Linode / OCI 凭据，确认能正常读取实例。

## 13. 常见错误

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `redirect_uri_mismatch` 或 GitHub 拒绝回调 | Redirect URI 不一致 | 检查协议、域名、端口和 `/api/auth/callback` 路径；不要有末尾 `/` |
| `GitHub rejected the App JWT` / `invalid_configuration` | App ID 或私钥不匹配 | 重新下载私钥，确认 `GITHUB_APP_ID` 和 PEM 属于同一个 App |
| `installation_forbidden` | App 没安装，或当前账号无权访问该安装 | 重新安装 App，确认安装账号和登录账号一致 |
| `repository_forbidden` | 仓库不是私有仓库，或没有在安装时选中 | 在 App 安装设置中只选中该私有仓库 |
| `invalid_install_state` | Setup URL 或 state 丢失；或勾选了 Redirect on update | 检查 Setup URL；把 **Redirect on update** 取消勾选；使用同一个域名重新安装 |
| `not_configured` | 缺少 GitHub 环境变量 | 看服务端日志里的缺失项，补齐 `.env` 后重启 |
| 点击安装 App 404 | `GITHUB_APP_SLUG` 填错 | 用 Public page URL 中 `/apps/` 后面的值 |
| `vault_locked` | 保险库尚未解锁 | 在页面输入保险库密码解锁；重启服务后需要重新解锁 |
| `github_user_not_allowed` | 登录账号不在白名单 | 把 GitHub 用户名加入 `CLOUDVM_ALLOWED_GITHUB_USERS` |

## 14. 安全清单

- Client secret 和 Private key 不要提交到 Git，不要贴到公开聊天或日志。
- `.env` 权限建议为 `600`；`cloudvm env set` 会自动处理 Linux 下的权限。
- App 只安装在保险库私有仓库，不要授予所有仓库权限。
- Webhook 保持关闭，不订阅事件。
- `CLOUDVM_ALLOW_ANY_GITHUB_USER` 默认不要启用；单人使用请配置白名单。
- 怀疑泄露时立即在 GitHub 重新生成 Client secret / Private key，并更新 `.env`、重启服务。
- GitHub 模式不是零知识方案：保险库解锁期间，Node 进程内存中会有凭据；服务器仍必须使用 HTTPS 并限制访问。

## 相关文档

- [快速开始](Quick-Start)
- [配置](Configuration)
- [安全说明](Security)
- [常见问题](FAQ)
- [GitHub 保险库设计与接口](https://github.com/DoriyaNet/CloudVMController/blob/main/docs/github-vault.md)
