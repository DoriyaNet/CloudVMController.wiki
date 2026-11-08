# 本地 API

后端只代理明确列出的操作，不提供任意 URL 转发。

## 路由

| 方法 | 路由 | 说明 |
| --- | --- | --- |
| `GET` | `/api/health` | 本地服务健康检查 |
| `GET` | `/api/session` | 连接配置状态 |
| `GET` | `/api/settings` | 令牌与代理的公开设置（不含明文凭据） |
| `POST` | `/api/settings/tokens` | 验证并添加令牌 |
| `POST` | `/api/settings/tokens/import-env` | 从 `.env` 导入回退令牌 |
| `POST` | `/api/settings/tokens/:id/activate` | 验证并设为默认令牌 |
| `POST` | `/api/settings/tokens/:id/test` | 测试指定令牌 |
| `DELETE` | `/api/settings/tokens/:id` | 删除本地保存的令牌 |
| `POST` | `/api/settings/oracle-accounts` | 验证并添加 OCI 账户 |
| `POST` | `/api/settings/oracle-accounts/:id/test` | 测试指定 OCI 账户 |
| `DELETE` | `/api/settings/oracle-accounts/:id` | 删除本地 OCI 账户 |
| `PUT` | `/api/settings/proxy` | 保存 SOCKS 代理设置 |
| `POST` | `/api/settings/proxy/test` | 测试代理连通性 |
| `POST` | `/api/settings/test-connection` | 同时诊断代理、Linode 令牌和 OCI 账户 |
| `GET` | `/api/overview` | 多云账户、实例、Linode 流量与活动 |
| `GET` | `/api/catalog` | 区域、规格和镜像 |
| `GET` | `/api/availability/:region` | 区域规格可用性 |
| `GET` / `POST` | `/api/instances` | 实例列表 / 创建实例 |
| `GET` | `/api/instances/:id/detail` | 实例详情、监控、备份和事件 |
| `GET` | `/api/instances/:id/ips` | 实例可交换的 IPv4 与 IPv6 地址 |
| `POST` | `/api/instances/:id/ip-swap` | 交换同区域实例的公网 IPv4 或 IPv6 路由段 |
| `POST` | `/api/instances/:id/ip-renew` | 为单个实例换新公网 IPv4 或 IPv6 路由段 |
| `POST` | `/api/instances/:id/actions/:action` | `boot`、`shutdown`、`reboot` |
| `DELETE` | `/api/instances/:id` | 删除实例 |
| `GET` | `/api/oracle/create-options` | 读取 OCI Compartment、可用域、Shape、镜像、VCN 和子网 |
| `GET` / `POST` | `/api/oracle/instances` | 列出 OCI 实例 / 创建 OCI 实例 |
| `GET` | `/api/oracle/instances/:ocid` | 读取单个 OCI 实例 |
| `GET` | `/api/oracle/instances/:ocid/detail` | OCI 实例详情、VNIC 地址、监控、备份和串口信息 |
| `GET` | `/api/oracle/instances/:ocid/metrics` | 读取 OCI 监控指标，可选 `window=1h\|6h\|24h\|7d` |
| `GET` / `POST` | `/api/oracle/instances/:ocid/backups` | 列出 / 创建启动卷备份 |
| `DELETE` | `/api/oracle/instances/:ocid/backups/:backupId` | 删除启动卷备份 |
| `GET` / `POST` | `/api/oracle/instances/:ocid/console` | 列出 / 创建串口连接 |
| `DELETE` | `/api/oracle/instances/:ocid/console/connections/:id` | 删除串口连接 |
| `POST` | `/api/oracle/instances/:ocid/console/histories` | 创建控制台历史采集 |
| `GET` | `/api/oracle/instances/:ocid/console/histories/:id/data` | 读取控制台历史文本 |
| `DELETE` | `/api/oracle/instances/:ocid/console/histories/:id` | 删除控制台历史 |
| `POST` | `/api/oracle/instances/:ocid/actions/:action` | `boot`、`shutdown`、`reboot` |
| `DELETE` | `/api/oracle/instances/:ocid` | 终止 OCI 实例，可保留启动卷和随实例创建的数据卷 |

## 凭据与路由

读取时，所有 Linode Web 令牌和 OCI 账户并行工作；只有在没有任何 Web 令牌时才使用服务端 `LINODE_API_TOKEN` 回退。

Linode 写操作按实例所属的 `tokenId` 路由，OCI 写操作按实例所属的 `accountId` 路由。创建 Linode 实例时由请求体中的 `tokenId` 指定目标账户，创建 OCI 实例时由请求体中的 `accountId` 指定目标账户。浏览器不发送或保存 API 令牌或 OCI 私钥。

终止 OCI 实例时，请求体还必须提供匹配的 `confirmation`。

## CSRF 请求头

所有写操作还需要携带 `X-CloudVMController: 1` 请求头。前端会自动添加；这个自定义头用于阻止跨站表单伪造请求（CSRF）。旧版 `X-Linode-Pilot` 请求头仍兼容。

## 相关文档

- 环境变量和服务配置：[配置](Configuration)
- 安全说明：[安全说明](Security)
- 开发和测试：[开发与测试](Development)
