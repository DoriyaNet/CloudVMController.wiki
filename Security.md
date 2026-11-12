# 安全说明

CloudVMController 支持两种模式：

- **local 模式**：没有内建用户登录系统，适合本机或 SSH 隧道访问。
- **GitHub 模式**：使用 GitHub App 登录，并把加密保险库保存到自己的私有仓库，适合远程服务器部署。

无论使用哪种模式，都不要直接把没有 TLS 和额外访问控制的服务暴露到公网。

## 默认防护

- 默认只监听 `127.0.0.1`，仅本机可访问。
- Linode 令牌和 OCI 私钥只保存在本地 Node 服务中，不会返回前端 JavaScript。
- **local 模式**下，Linode 令牌、OCI RSA 私钥和代理密码使用 AES-256-GCM 加密后保存在 `data/settings.json`，密钥独立存放在 `data/.key`；GitHub 模式下改为加密保存到私有仓库保险库。
- 浏览器不会保存令牌或 OCI 私钥；前端只能看到掩码信息。
- OCI 私钥仅用于本地生成 `Authorization: Signature ...` 请求头，不会写入日志。
- 服务端不记录 Authorization 头、令牌或私钥内容。
- 页面使用 CSP、`X-Frame-Options: DENY`、`nosniff` 等响应头。
- `.env` 和 `data/` 已加入 `.gitignore`，不要把这两个路径提交到仓库。
- Linode 删除实例与 OCI 终止实例都需要输入完整实例名称二次确认。
- 所有写操作需要携带 `X-CloudVMController: 1` 请求头，用于阻止跨站表单伪造请求（CSRF）；旧版 `X-Linode-Pilot` 请求头仍兼容。

## GitHub App 模式

远程服务器建议启用 GitHub App 模式。创建 App、选择权限和填写环境的完整步骤见 [创建 GitHub App](GitHub-App)。

- 只有通过 GitHub OAuth 登录且在白名单中的账号可以进入。
- App 只需要私有仓库的 Contents read/write 和 Metadata read-only，不要授予所有仓库权限。
- 保险库密文保存在私有仓库的 `.cloudvm/vault.json`，服务器不把保险库明文凭据写入磁盘。
- 保险库密码在解锁时提交给自托管 Node 服务，仅保存在进程内存中；重启、锁定或退出后需要重新解锁。
- GitHub 模式仍然需要 HTTPS 反向代理；建议设置 `APP_ORIGIN`，反向代理时设置 `CLOUDVM_TRUST_PROXY=1`。
- 默认要求配置 `CLOUDVM_ALLOWED_GITHUB_USERS` 或 `CLOUDVM_ALLOWED_GITHUB_IDS`；不要随意启用 `CLOUDVM_ALLOW_ANY_GITHUB_USER=1`。
- Webhook 不需要开启，也不需要订阅事件。

GitHub 模式不是零知识证明：服务端解锁保险库时必然能接触凭据；服务器被攻破仍然会导致凭据泄露。GitHub 提交历史也会保留旧版本密文，彻底清除时需要重写仓库历史或轮换凭据。

## 远程访问

如需远程访问，优先启用 [GitHub App 模式](GitHub-App)，并在前面部署带 HTTPS 的反向代理。local 模式本身不提供登录、会话管理或 TLS；只有已经在反向代理层完成鉴权和 HTTPS 时，才考虑使用 `CLOUDVM_ALLOW_INSECURE_REMOTE=1` 逃生开关。

## 密钥丢失

如果 `data/.key` 丢失，已保存的令牌、OCI 私钥和代理密码将无法解密。此时删除 `data/` 后重新在页面添加凭据即可；这不会影响 Linode Personal Access Token 或 OCI API 密钥本身。

## 操作风险

- Linode 删除会永久移除磁盘、配置和公网地址。
- OCI 终止不可逆且是异步操作，默认不保留启动卷。
- OCI `STOP` / `RESET` 是强制电源操作，不会先等待操作系统优雅关机。
- OCI 启动卷备份不是整机快照，删除备份后无法恢复该时间点。
- 换新公网 IP 会中断 SSH 和对外服务，IPv6 换新不可撤销。

执行上述操作前请确认业务可以短暂中断、数据已备份，并了解可能产生的费用。

## 相关文档

- GitHub App 创建步骤：[创建 GitHub App](GitHub-App)
- 环境变量和数据目录：[配置](Configuration)
- 本地 API 与 CSRF 请求头：[本地 API](Local-API)
- 常见安全问题排查：[常见问题](FAQ)
