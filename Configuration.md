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

示例：

```dotenv
HOST=127.0.0.1
PORT=4173
LINODE_API_TOKEN=
```

## `.env` 的作用

`.env` 只用于可选的回退令牌和服务启动参数。Linode API 令牌、OCI API 密钥、默认令牌和 SOCKS 代理都在「连接与设置」页面管理，保存后立即生效。

修改 `.env` 后需要重启 Node 服务，因为环境变量在服务启动时读取。

如果存在 `LINODE_API_TOKEN`，可以在「连接与设置」点击「从 .env 导入」将它迁移到 Web 管理；导入后可以删除该环境变量。所有 Web 管理的令牌都会一起工作，回退值只在没有任何 Web 令牌时使用。

## 数据目录

默认运行数据保存在 `./data`：

- `data/settings.json`：加密后的 Linode 令牌、OCI 私钥、代理凭据和公开设置。
- `data/.key`：用于 AES-256-GCM 加密的本地密钥。

可以通过 `CLOUDVM_DATA_DIR` 改到其他目录。`.env` 和 `data/` 已加入 `.gitignore`，不要把这两个路径提交到仓库。

如果 `data/.key` 丢失，已保存的令牌、OCI 私钥和代理密码将无法解密。此时删除 `data/` 后重新在页面添加凭据即可；这不会影响 Linode Personal Access Token 或 OCI API 密钥本身。

## 网络与端口

默认只监听 `127.0.0.1:4173`，仅本机可访问。如果 `4173` 被占用，可以在 `.env` 中修改 `PORT`，或停止占用该端口的程序。

`LINODE_API_BASE` 只应在使用兼容 API 代理或运行测试时修改；普通用户保持默认值即可。

## 相关文档

- 安装和首次连接：[快速开始](Quick-Start)
- 本地代理使用：[使用指南](Usage)
- 安全说明：[安全说明](Security)
- 本地 API 路由：[本地 API](Local-API)
