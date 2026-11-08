# Oracle Cloud

OCI 不使用普通 Bearer Token，而是对每个请求做 RSA-SHA256 签名。控制台会在本地服务端完成签名，私钥不会发送到浏览器。

## 1. 创建 API 密钥

1. 打开 OCI 控制台右上角的「我的概要信息」。
2. 在左侧选择「API 密钥」，点击「添加 API 密钥」。
3. 选择「生成 API 密钥对」，下载私钥并立即妥善保存；OCI 只允许下载一次。
4. 记录弹窗中的 **Fingerprint**、当前 **User OCID** 和 **Tenancy OCID**。
5. 确认控制台所在系统时钟准确；OCI 会拒绝时间偏差过大的签名请求。

## 2. 配置 IAM 权限

建议为控制台创建专用 IAM 用户组。下面是覆盖当前控制台全部 OCI 功能的最小实用策略示例；请把 `<compartment_name>` 替换为目标 Compartment：

```text
Allow group CloudVMOperators to manage instances in compartment <compartment_name>
Allow group CloudVMOperators to inspect vcns in compartment <compartment_name>
Allow group CloudVMOperators to use subnets in compartment <compartment_name>
Allow group CloudVMOperators to use vnics in compartment <compartment_name>
Allow group CloudVMOperators to inspect vnic-attachments in compartment <compartment_name>
Allow group CloudVMOperators to use network-security-groups in compartment <compartment_name>
Allow group CloudVMOperators to read instance-images in tenancy
Allow group CloudVMOperators to read app-catalog-listing in tenancy
Allow group CloudVMOperators to read metrics in compartment <compartment_name>
Allow group CloudVMOperators to manage boot-volume-backups in compartment <compartment_name>
Allow group CloudVMOperators to use volumes in compartment <compartment_name>
Allow group CloudVMOperators to manage volume-attachments in compartment <compartment_name>
Allow group CloudVMOperators to manage console-histories in compartment <compartment_name>
Allow group CloudVMOperators to manage instance-console-connection in compartment <compartment_name>
Allow group CloudVMOperators to inspect compartments in tenancy
```

- `manage instances` 用于实例发现、启动、关闭、重启、创建和终止。
- `inspect vcns`、`use subnets`、`use vnics`、`inspect vnic-attachments` 和 `use network-security-groups` 用于读取网络、展示 VNIC 地址和创建实例。
- `read instance-images` 与 `read app-catalog-listing` 用于列出可用镜像；创建页会同时读取 Tenancy 根 Compartment 和当前 Compartment 的镜像，以覆盖平台镜像与自定义镜像。若只使用目标 Compartment 的自定义镜像，可将镜像权限缩小到该 Compartment。
- `read metrics` 用于查询 `oci_computeagent` 监控数据。
- `manage boot-volume-backups` 与 `use volumes` 用于创建、读取和删除启动卷备份。创建备份还需要启动卷的写权限，因此这里使用 `use volumes`。
- `manage volume-attachments` 用于终止挂载了卷的实例；`use volumes` 同时覆盖启动卷和数据卷。
- `manage console-histories` 用于采集、读取和删除控制台历史；`manage instance-console-connection` 用于创建和删除串口 SSH 连接。
- `inspect compartments in tenancy` 用于自动发现可访问的子 Compartment。如果不希望扫描全租户，可在界面填写固定 Compartment OCID，并省略此权限。
- 在父 Compartment 创建策略时，权限会覆盖其子 Compartment。如果组织要求更细粒度隔离，请分别在目标 Compartment 授权。
- 如果镜像、VCN/子网或启动卷位于与控制台所选 Compartment 不同的位置，请把对应策略语句改为这些资源所在的 Compartment。
- OCI 根 Compartment 的 OCID 就是 Tenancy OCID；填写 Tenancy OCID 作为 Compartment 也是有效的。

只读浏览可把写权限替换为 `read instances`、`inspect vcns`、`inspect subnets`、`inspect vnics`、`inspect vnic-attachments`、`read instance-images`、`read metrics`、`inspect boot-volume-backups`、`inspect volumes`、`read console-histories` 和 `inspect instance-console-connection`。创建、备份、串口连接和终止仍需要写权限。

权限定义参考：

- [Core Services IAM Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm)
- [Monitoring IAM Policies](https://docs.oracle.com/en-us/iaas/Content/Security/Reference/monitoring_security.htm)
- [Compute Instance Metrics](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computemetrics.htm)

生产环境请按实际 Compartment 缩小授权范围，不要直接复用管理员账户。

## 3. 在控制台添加账户

1. 打开「连接与设置」→「Oracle Cloud 账户」→「添加 OCI 账户」。
2. 填写名称、Tenancy OCID、User OCID、区域、API 密钥指纹和 PEM 私钥。
3. Compartment OCID 可留空。留空时控制台会扫描租户与所有可访问子 Compartment；填写后只读取指定范围。
4. 点击「验证并保存」。验证会实际调用 OCI Compute API 检查签名和读取权限。

区域字段内置 OCI 官方商业区域列表，按亚太、欧洲、中东与非洲、北美和拉丁美洲分组，显示中文名称、英文区域名和区域代码，并支持按名称或代码搜索。政府云或列表尚未覆盖的新区域，可选择「其他区域」并手动输入区域标识符。

目前一个配置对应一个 OCI 区域。如果同一租户在多个区域有实例，请按区域分别添加账户配置。控制台会按实例的 OCID 与账户 ID 分离路由，不会把不同租户的同名实例合并。

## 4. OCI 支持范围

当前支持：

- 列出同一区域内的 OCI Compute 实例，包括根 Compartment 和可访问子 Compartment。
- 展示生命周期状态、Shape、OCPU、内存、可用域、Compartment、创建时间和标签。
- 读取 VNIC 私网 IPv4、公网 IPv4 和 IPv6 地址。
- 启动（`START`）、关闭（`STOP`）和重启（`RESET`）实例。
- 从现有 VCN 与子网创建 OCI Compute 实例，支持 Flexible Shape 的 OCPU / 内存配置、SSH 公钥和 Cloud-init。
- 查看 CPU、内存、负载、网络与磁盘吞吐监控，支持 `1h`、`6h`、`24h`、`7d` 时间范围。
- 查看、创建和删除启动卷备份。
- 创建 RSA 串口连接、展示 OCI 返回的 SSH 连接串，以及采集、读取和删除控制台历史。
- 终止实例，可选择保留启动卷和随实例创建的数据卷。

暂不支持：在浏览器内建立交互式串口 / VNC 终端、整机快照与一键整机恢复、修改安全列表、路由表或 OCI 公网 IP。串口功能提供连接命令和控制台历史，实际串口交互需要使用本机 SSH 客户端。

关闭与重启会使用 OCI 的强制电源操作 `STOP` / `RESET`，不会先等待操作系统优雅关机。创建、备份和终止都是异步操作，控制台发出请求后就返回；实际完成时间由 OCI 决定。

## 5. 创建 OCI 实例

1. 打开「部署实例」，切换到 Oracle Cloud。
2. 选择 OCI 账户、Compartment 和可用域。
3. 选择 Shape；Flexible Shape 还需要填写 OCPU 与内存。
4. 选择与 Shape 架构兼容的系统镜像或自定义镜像。
5. 选择现有的 VCN 与子网，按需分配公网 IPv4。
6. 至少填写一个 SSH 公钥；可选填写 Cloud-init 用户数据。
7. 点击「创建 OCI 实例」。

控制台不会自动创建 VCN、子网、安全列表或路由表，也不会把用户数据写入本地存储。创建请求使用 OCI `LaunchInstance` API，实例通常先进入 `PROVISIONING`，之后才会变为 `RUNNING`。

可用域容量、Shape 限制、镜像兼容性和租户配额由 OCI 决定；如果返回权限或容量错误，需要到 OCI 控制台或 IAM 中处理。

Cloud-init 用户数据最多 64 KB（UTF-8），后端会转换为 OCI 所需的 Base64 `metadata.user_data`。SSH 公钥会写入 `metadata.ssh_authorized_keys`。

## 6. OCI 监控

OCI 实例详情会读取 `oci_computeagent` 命名空间的指标，并展示 CPU、内存、1 分钟负载、网络入站 / 出站和磁盘读取 / 写入。可切换 `1h`、`6h`、`24h` 和 `7d`。

- 实例必须启用 Compute Instance Monitoring 插件。
- Oracle Cloud Agent 必须运行，并且实例能访问 OCI Monitoring 服务。
- 当前凭据需要 `read metrics` 权限。
- 没有返回数据时，控制台会显示原因，不会生成模拟指标。

## 7. 启动卷备份

实例详情中的「启动卷备份」区域会先读取启动卷附件，再列出该启动卷的手工备份。

- 这是 Block Volume 的**启动卷备份**，不是整台实例快照，也不会备份内存、临时盘或其他未挂载卷。
- 创建备份是异步操作，可能需要数分钟到数小时才变为 `AVAILABLE`。
- 创建备份需要启动卷写权限，因此 IAM 示例使用 `use volumes` 配合 `manage boot-volume-backups`。
- 删除备份需要显式确认；删除后无法恢复该时间点。
- 备份与恢复会产生 OCI 存储费用。本控制台不提供一键整机恢复；恢复通常需要从启动卷备份创建新的启动卷，再挂载到新实例。

## 8. 串口控制台

「串口控制台」区域用于管理 OCI Instance Console Connection 和 Console History：

1. 创建串口连接，填写一个 OpenSSH RSA 公钥（`ssh-rsa ...`）。
2. 复制 OCI 返回的 SSH 连接命令，在自己的终端中使用对应私钥建立 SSH / VNC 隧道。
3. 连接前核对详情中显示的 `serviceHostKeyFingerprint`。
4. 可按需采集控制台历史；状态变为 `SUCCEEDED` 或 `AVAILABLE` 后可查看启动日志，并可删除历史记录。

浏览器不会保存私钥，也不会内嵌交互式终端。串口连接和日志访问需要相应的 IAM 权限，且实例必须已完成创建。

## 9. 终止 OCI 实例

1. 打开 OCI 实例详情，滚动到「终止此 OCI 实例」。
2. 输入与实例显示名称完全一致的名称。
3. 选择是否保留启动卷，以及是否保留随实例创建的数据卷。
4. 提交后实例进入 `TERMINATING`，随后从活动实例列表消失。

终止不可逆且是异步操作。默认不保留启动卷；本控制台默认保留随实例创建的数据卷，取消勾选才会删除。无论是否为保留卷，都应确认卷中数据已备份，并注意保留卷仍会继续产生存储费用。

## 相关文档

- 通用开关机与账户路由：[使用指南](Usage)
- 环境变量和服务配置：[配置](Configuration)
- 凭据存储与安全：[安全说明](Security)
- OCI 错误排查：[常见问题](FAQ)
