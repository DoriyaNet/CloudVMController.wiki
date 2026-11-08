# 常见问题

## 页面提示「令牌权限不足」

检查令牌是否拥有 Linodes Read / Write 权限。删除、创建和开关机都需要写权限。

## 余额或流量显示不可用

令牌缺少 Account Read Only 权限。实例管理不受影响。

## 端口被占用

在 `.env` 中修改 `PORT`，或关闭占用 `4173` 的程序。

## SOCKS 代理测试失败

确认代理进程正在运行、地址和端口正确。Clash 的混合端口通常是 `7890`，v2ray 常见 `10808`，独立 SOCKS 服务常见 `1080`。

优先使用 `socks5h://`，让代理端解析 DNS；如果代理只监听 IPv4，避免使用 `localhost`，改为 `127.0.0.1`。

## 修改 `.env` 后没有生效

环境变量在服务启动时读取，需要停止并重新运行 `npm start`。

## 401 / Token invalid

令牌可能已过期、被撤销，或粘贴时包含了多余字符。在「连接与设置」中逐个测试令牌；如仍失败，重新生成令牌后添加并设为默认。若走代理，先用「测试代理」排除网络问题。

## OCI 签名失败 / NotAuthenticated

依次检查 Tenancy OCID、User OCID、Fingerprint 和私钥是否来自同一组 API Key；确认私钥完整包含 `BEGIN PRIVATE KEY` 和 `END PRIVATE KEY`；确认本机与 OCI 的时间偏差不超过几分钟。若刚生成密钥，OCI 控制台可能需要短暂时间同步。

## OCI 实例列表为空或缺少子 Compartment

确认 IAM 策略允许 `read instances` 或 `manage instances`，并允许 `inspect compartments in tenancy`。也可以直接填写目标 Compartment OCID，绕过自动发现。

一个 OCI 配置只读取一个区域，多区域实例需要添加多个配置。

## 创建 OCI 实例失败

先确认 IAM 策略包含 `manage instances`、`use subnets`、`use vnics`、`use network-security-groups`、`read instance-images` 和 `read app-catalog-listing`。

再检查所选可用域是否有容量、Shape 与镜像架构是否兼容、SSH 公钥是否有效，以及租户配额是否足够。OCI 返回 `LimitExceeded` 或 `Out of host capacity` 时需要换可用域、Shape 或稍后重试。

## OCI 监控没有数据

确认实例已启用 Compute Instance Monitoring 插件、Oracle Cloud Agent 正在运行，并且实例可以访问 OCI Monitoring 服务。凭据还需要 `read metrics` 权限。新建实例或刚启用插件时，指标可能出现延迟。

## OCI 启动卷备份不可用或一直创建中

读取启动卷需要 `inspect volumes`，创建 / 删除备份需要 `manage boot-volume-backups` 和 `use volumes`。备份是异步的，可能需要数分钟到数小时；期间状态会停留在 `CREATING`。

这里显示的是启动卷备份，不是整机快照，也不能直接恢复整台实例。

## OCI 串口连接无法登录

OCI 串口连接只接受 RSA 公钥。创建连接后需要复制 OCI 返回的完整 SSH 命令，在本机使用对应私钥连接，并核对 `serviceHostKeyFingerprint`。

读取连接和控制台历史还需要 `manage instance-console-connection`、`manage console-histories` 和 `read instance-images` 权限。本控制台不会在浏览器中建立交互式串口终端。

## OCI 详情没有公网 IP

读取 VNIC 需要额外的 `inspect vnics` 权限；没有时不影响启动、关闭和重启。也可能是实例确实没有分配公网 IP。请到 OCI 控制台确认 VNIC 与 Public IP 绑定。

## 页面显示已连接，但概览加载失败

打开「连接与设置」点击「测试连接」，它会分别检查代理、Linode 令牌和 OCI 账户。若 Linode 令牌正常但概览失败，检查是否缺少 Account / Events 只读权限。

## 相关文档

- 令牌权限：[Linode](Linode)
- OCI 密钥与 IAM：[Oracle Cloud](Oracle-Cloud)
- 代理配置：[使用指南](Usage)
- 环境变量：[配置](Configuration)
