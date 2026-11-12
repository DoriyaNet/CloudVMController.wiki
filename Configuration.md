# 配置

## 环境变量

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LINODE_API_TOKEN` | 空 | 可选的回退令牌；Web 中启用的令牌优先 |
| `HOST` | `127.0.0.1` | 监听地址 |
| `PORT` | `4173` | 本地端口 |
| `CLOUDVM_DATA_DIR` | `./data` | 加密设置与密钥的保存目录 |
| `LINODE_API_BASE` | `https://api.linode.com/v4` | API 地址，仅用于兼容代理或测试 |

旧版本的 `LINODE_PILOT_DATA_DIR` 仍可作为 `CLOUDVM_DATA_DIR` 的兼容回退。

## GitHub App 模式

远程服务器建议启用 GitHub App 登录和私有仓库保险库。创建 App 的逐项说明见 [创建 GitHub App](GitHub-App)。

| 环境变量 | 是否必需 | 说明 |
| --- | --- | --- |
| `CLOUDVM_AUTH_MODE` | 推荐 | 设为 `github`；设为 `local` 使用本机加密设置 |
| `GITHUB_APP_ID` | 必需 | GitHub App 的 App ID |
| `GITHUB_APP_CLIENT_ID` | 必需 | GitHub App 的 Client ID |
| `GITHUB_APP_CLIENT_SECRET` | 必需 | 生成的 Client secret |
| `GITHUB_APP_PRIVATE_KEY` | 必需 | PEM 私钥；可写成 `@/path/to/private-key.pem` |
| `GITHUB_APP_SLUG` | 必需 | Public page URL 里的 slug |
| `SESSION_SECRET` | 必需 | 至少 32 字节的随机值，例如 `openssl rand -base64 48` |
| `APP_ORIGIN` | 推荐 | 最终 HTTPS 地址，例如 `https://cloudvm.example.com` |
| `CLOUDVM_ALLOWED_GITHUB_USERS` | 必需（或改用 IDs / 显式多用户开关） | 允许登录的 GitHub 用户名，逗号分隔 |
| `CLOUDVM_ALLOWED_GITHUB_IDS` | 可选 | 允许登录的 GitHub 数字用户 ID |
| `CLOUDVM_ALLOW_ANY_GITHUB_USER` | 可选 | 设为 `1` 才允许任意 GitHub 用户；默认不要启用 |
| `CLOUDVM_TRUST_PROXY` | 反向代理时推荐 | 设为 `1`，信任本地反向代理的 `X-Forwarded-*` 请求头 |
| `CLOUDVM_SECURE_COOKIES` | 可选 | TLS 在 Node 之前终止且 `APP_ORIGIN` 不是 HTTPS 时设为 `1` |
| `CLOUDVM_ALLOW_INSECURE_REMOTE` | 不推荐 | 仅用于反向代理已强制鉴权的 local 模式逃生开关 |

也可以直接运行 `cloudvm`，在 TUI 的「环境变量管理 → GitHub 鉴权与保险库」中选择并修改，不需要手工编辑 `.env`。

示例：

```dotenv
HOST=127.0.0.1
PORT=4173
LINODE_API_TOKEN=
```

## `.env` 的作用

`.env` 用于回退令牌、服务启动参数和 GitHub App 模式配置。Linode API 令牌、OCI API 密钥、默认令牌和 SOCKS 代理通常仍在「连接与设置」页面管理；GitHub 模式下它们会加密保存到私有仓库保险库。

修改 `.env` 后需要重启 Node 服务，因为环境变量在服务启动时读取。

如果存在 `LINODE_API_TOKEN`，可以在「连接与设置」点击「从 .env 导入」将它迁移到 Web 管理；导入后可以删除该环境变量。所有 Web 管理的令牌都会一起工作，回退值只在没有任何 Web 令牌时使用。

## 数据目录

local 模式的运行数据保存在 `./data`：

- `data/settings.json`：加密后的 Linode 令牌、OCI 私钥、代理凭据和公开设置。
- `data/.key`：用于 AES-256-GCM 加密的本地密钥。

可以通过 `CLOUDVM_DATA_DIR` 改到其他目录。`.env` 和 `data/` 已加入 `.gitignore`，不要把这两个路径提交到仓库。

GitHub 模式下，Linode Token、OCI 私钥和代理配置加密保存在私有仓库的 `.cloudvm/vault.json`；本地 `data/` 只在首次创建保险库时作为旧设置导入来源。

如果 `data/.key` 丢失，已保存的令牌、OCI 私钥和代理密码将无法解密。此时删除 `data/` 后重新在页面添加凭据即可；这不会影响 Linode Personal Access Token 或 OCI API 密钥本身。

## 网络与端口

默认只监听 `127.0.0.1:4173`，仅本机可访问。如果 `4173` 被占用，可以在 `.env` 中修改 `PORT`，或停止占用该端口的程序。

`LINODE_API_BASE` 只应在使用兼容 API 代理或运行测试时修改；普通用户保持默认值即可。

## 相关文档

- 安装和首次连接：[快速开始](Quick-Start)
- 本地代理使用：[使用指南](Usage)
- 安全说明：[安全说明](Security)
- 本地 API 路由：[本地 API](Local-API)
