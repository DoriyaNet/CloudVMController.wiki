# 安全说明

这个项目是本地控制台，本身没有用户登录系统，**不要直接把 `HOST=0.0.0.0` 的服务暴露到公网**。

## 默认防护

- 默认只监听 `127.0.0.1`，仅本机可访问。
- Linode 令牌和 OCI 私钥只保存在本地 Node 服务中，不会返回前端 JavaScript。
- Linode 令牌、OCI RSA 私钥和代理密码使用 AES-256-GCM 加密后保存在 `data/settings.json`，密钥独立存放在 `data/.key`。
- 浏览器不会保存令牌或 OCI 私钥；前端只能看到掩码信息。
- OCI 私钥仅用于本地生成 `Authorization: Signature ...` 请求头，不会写入日志。
- 服务端不记录 Authorization 头、令牌或私钥内容。
- 页面使用 CSP、`X-Frame-Options: DENY`、`nosniff` 等响应头。
- `.env` 和 `data/` 已加入 `.gitignore`，不要把这两个路径提交到仓库。
- Linode 删除实例与 OCI 终止实例都需要输入完整实例名称二次确认。
- 所有写操作需要携带 `X-CloudVMController: 1` 请求头，用于阻止跨站表单伪造请求（CSRF）；旧版 `X-Linode-Pilot` 请求头仍兼容。

## 远程访问

如需远程访问，请在前面部署带 HTTPS 和身份认证的反向代理，并限制来源 IP。控制台自身不提供登录、会话管理或 TLS。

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

- 环境变量和数据目录：[配置](Configuration)
- 本地 API 与 CSRF 请求头：[本地 API](Local-API)
- 常见安全问题排查：[常见问题](FAQ)
