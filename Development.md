# 开发与测试

## 命令

```powershell
# 自动重启开发服务
npm run dev

# 运行后端集成测试
npm test
```

测试使用 Node 内置测试运行器，并启动内置模拟 Linode API、会校验收签名的模拟 OCI API 和 SOCKS5 服务，不会访问真实账户。

## 测试覆盖

- 静态页面与安全响应头
- 多令牌加密存储、切换和删除，公开接口不泄露凭据
- 多账户实例聚合、账户筛选和操作路由
- 本地 SOCKS5 代理转发
- 账户概览代理
- Linode 分页参数校验（`page_size` 必须为 25–500）
- 实例开关机参数校验
- 实例间 IPv4 / IPv6 路由段交换、区域校验和权限错误
- 单机 IPv4 / IPv6 换新、前缀校验、过渡状态和旧地址清理警告
- 换新 IP 弹窗的 IPv4、IPv6、`/56`、SLAAC 和确认状态
- 创建实例字段白名单和 Cloud-init Base64 编码
- Root 认证校验
- 实例详情和事件过滤
- OCI RSA-SHA256 请求签名校验、加密私钥存储和公开接口脱敏
- OCI 根 / 子 Compartment 实例发现、VNIC 地址读取和启动 / 关闭操作
- OCI 创建选项、租户 / 子 Compartment 镜像合并、实例创建与字段校验
- OCI 监控指标、启动卷备份、串口连接 / 控制台历史、终止实例和卷保留参数
- OCI 备份与控制台资源的实例归属校验、CSRF 保护和终止名称确认
- Linode 与 Oracle 实例聚合、账户筛选、OCI 区域中文选项及 UI 渲染
- OCI 创建、监控、备份、串口和终止界面的渲染状态与按钮

## 项目结构

```text
.
├── public/
│   ├── index.html              # 应用外壳、图标和静态结构
│   ├── styles.css              # 深色主题与响应式布局
│   ├── favicon.svg
│   └── js/
│       ├── app.js              # 状态、路由、交互和数据加载
│       ├── api.js              # 本地 API 客户端
│       ├── oracle-regions.js   # OCI 区域代码、中文名称与分组
│       ├── views.js            # 页面和详情渲染
│       ├── charts.js           # 24 小时监控 SVG 图表
│       ├── select.js           # 自定义下拉菜单
│       ├── utils.js            # 格式化、密码和状态工具
│       └── icons.js            # 内联 SVG 图标
├── server/
│   ├── index.js                # 启动、.env 加载和优雅关闭
│   ├── app.js                  # 路由、校验、静态服务和安全头
│   ├── linode.js               # Linode API 客户端、分页与 SOCKS 代理
│   ├── oracle.js               # OCI 签名、Compute、Monitoring、备份与串口客户端
│   └── settings-store.js       # 多令牌、OCI 账户、代理和本地加密存储
├── scripts/
│   ├── cloudvm.ps1             # Windows cloudvm 快捷指令
│   └── cloudvm.sh              # Linux cloudvm 快捷指令
├── tests/
│   ├── app.test.js             # Node 内置测试
│   └── helpers/                # 模拟 Linode API、OCI API 与 SOCKS5 服务
├── data/                       # 运行时生成，已忽略：settings.json 与 .key
├── install.ps1                 # Windows 一键安装
├── install.cmd                 # Windows 双击安装入口
├── install.sh                  # Linux 一键安装
├── .gitattributes
├── .env.example
├── package-lock.json
└── package.json
```

## 技术栈

- Node.js 内置 `http` 服务，无 Web 框架。
- 原生 JavaScript 前端，无构建步骤。
- 唯一运行时依赖 `socks-proxy-agent`。
- 凭据使用 Node `crypto` 的 AES-256-GCM 加密。

## 相关文档

- 本地 API 路由：[本地 API](Local-API)
- 环境变量：[配置](Configuration)
- 常见问题排查：[常见问题](FAQ)
