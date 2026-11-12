# Windows 一键安装

安装脚本适用于 Windows 10 / 11 与 PowerShell 5.1+，默认安装到当前用户目录，不需要管理员权限。

Linux / WSL 用户请使用 [Linux 一键安装](Linux-Install)。

## 从仓库安装

在仓库根目录执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

也可以直接双击 `install.cmd`。安装完成后会注册 `cloudvm` 快捷指令，默认启动服务，但**不会自动打开浏览器**。远程服务器建议继续阅读 [创建 GitHub App](GitHub-App)。

如果希望安装但不立即启动：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -NoStart
```

## 从 GitHub 一键安装

没有克隆仓库时，可以直接运行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr https://raw.githubusercontent.com/DoriyaNet/CloudVMController/main/install.ps1 -UseBasicParsing | iex"
```

这种方式会把项目安装到 `%LOCALAPPDATA%\CloudVMController\app`，并使用 GitHub 压缩包更新。

## 安装脚本会做什么

- 检查系统中是否存在 Node.js 20+。
- 如果没有合格版本，下载官方 Windows 便携版 Node.js，并校验 SHA256。
- 从本地项目或 GitHub 下载应用文件。
- 执行 `npm ci`，失败时回退到 `npm install`。
- 创建 `cloudvm` 快捷指令并写入用户 PATH。
- 写入本地配置，记录安装目录、Node 路径和更新模式。
- 在安装目录创建 `.env`；如果文件缺失或为空，后续启动服务或运行 `cloudvm` 时会自动补建。
- 默认启动服务，但不打开浏览器；需要时手动执行 `cloudvm open`。

## 快捷指令

| 命令 | 作用 |
| --- | --- |
| `cloudvm` | 进入全屏 TUI 菜单 |
| `cloudvm menu` / `cloudvm tui` | 进入 TUI 菜单 |
| `cloudvm start` | 启动服务（不打开浏览器） |
| `cloudvm stop` | 停止由 `cloudvm` 启动的服务 |
| `cloudvm restart` | 重启服务 |
| `cloudvm status` | 查看运行状态、PID 和版本 |
| `cloudvm open` | 手动打开 Web 界面（桌面环境） |
| `cloudvm logs` | 查看日志，`-Tail N` 指定行数，`-Follow` 持续输出 |
| `cloudvm env list/get/set/unset` | 查看或修改 `.env` |
| `cloudvm update` | 更新软件、启动脚本并重新安装依赖 |
| `cloudvm version` | 查看应用与脚本版本 |
| `cloudvm help` | 显示帮助 |

常用选项：

- `-NoRestart`：更新完成后不自动重启服务。
- `-Force`：更新时强制覆盖本地修改；会丢弃安装目录中的未提交改动。
- `-Proxy <url>`：GitHub 下载代理，例如 `http://127.0.0.1:7890`。

## 更新模式

安装脚本会根据安装目录判断更新方式：

- **Git 模式**：从现有 Git 仓库安装时使用 `git pull --ff-only` 更新。存在未提交修改时会拒绝更新，除非使用 `-Force`。
- **压缩包模式**：从 GitHub 一键安装时下载 `main` 分支压缩包，替换 `public`、`server`、`tests`、`scripts` 和根目录文件，同时保留 `data/` 与 `.env`。

`cloudvm update` 会重新安装依赖，并在更新前停止服务、更新后自动重启。

如果服务正在运行但不是由 `cloudvm` 启动，`cloudvm update` 会拒绝执行；请先手动停止该进程，避免覆盖正在使用的文件。

菜单中的「更新软件（含脚本）」会同时同步启动脚本。`cloudvm update-script` 仅作为单独修复 `cloudvm.ps1` / `install.ps1` 的高级命令保留。

如果 GitHub 下载需要代理，可以使用：

```powershell
cloudvm update -Proxy http://127.0.0.1:7890
```

也可以设置环境变量 `CLOUDVM_PROXY`、`HTTPS_PROXY` 或 `HTTP_PROXY`。安装脚本同样支持 `-Proxy`。

## 安装位置

| 路径 | 内容 |
| --- | --- |
| `%LOCALAPPDATA%\CloudVMController\app` | 一键安装的应用目录（从仓库安装时则为仓库目录） |
| `%LOCALAPPDATA%\CloudVMController\bin` | `cloudvm.ps1` 与 `cloudvm.cmd` |
| `%LOCALAPPDATA%\CloudVMController\config.json` | 安装目录、Node 路径、更新模式 |
| `%LOCALAPPDATA%\CloudVMController\logs` | 服务 stdout / stderr 日志 |
| `%LOCALAPPDATA%\CloudVMController\runtime` | 需要时下载的便携版 Node.js |
| `%LOCALAPPDATA%\CloudVMController\cloudvm.pid` | 由 `cloudvm` 启动的进程 PID |
| `%LOCALAPPDATA%\CloudVMController\app\.env` | 环境变量文件；安装时创建 |

从仓库安装时，应用数据仍保存在仓库的 `data/` 目录。

## 安装选项

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 `
  -InstallDir "D:\Apps\CloudVMController" `
  -NoStart `
  -NoPath
```

| 选项 | 说明 |
| --- | --- |
| `-InstallDir <path>` | 自定义安装目录 |
| `-NoStart` | 安装完成后不启动服务（`-NoLaunch` 仍兼容） |
| `-NoPath` | 不修改用户 PATH |
| `-SkipDeps` | 跳过 `npm` 依赖安装 |
| `-Force` | 下载失败时不回退到已有安装，直接报错 |
| `-Proxy <url>` | 下载 Node.js / GitHub 时使用代理 |
| `-SetEnv KEY=VALUE` | 安装时写入或覆盖 `.env`，可重复；别名 `-Env` |

## 卸载

目前没有自动卸载命令。手动卸载时：

1. 执行 `cloudvm stop`。
2. 从用户 PATH 中移除 `%LOCALAPPDATA%\CloudVMController\bin`。
3. 删除 `%LOCALAPPDATA%\CloudVMController`。
4. 如果安装目录是 Git 仓库，不要删除仓库；一键安装的默认应用目录可以一并删除。
5. 如需彻底清理应用数据，再删除对应安装目录下的 `data/`。

删除 `data/` 会同时删除加密设置和本地密钥，操作前请确认不再需要已保存的凭据。

## 故障排查

**运行 `cloudvm` 提示找不到命令**

打开新的终端窗口。PATH 修改只对新启动的进程生效；如果仍然无效，检查用户 PATH 是否包含 `%LOCALAPPDATA%\CloudVMController\bin`。

**PowerShell 禁止运行脚本**

使用 `install.cmd`，或按文档中的命令显式传入 `-ExecutionPolicy Bypass`。

**Node.js 下载失败**

手动安装 Node.js 20+ 后重新运行 `install.ps1`。也可以使用 `-Proxy` 或设置 `HTTPS_PROXY`。

**端口被占用**

运行 `cloudvm` 进入「环境变量管理 → 基础连接 → 端口 PORT」，或执行 `cloudvm env set PORT=8080`，然后执行 `cloudvm restart`。

**更新提示存在未提交的修改**

先提交或暂存安装目录中的修改，再运行 `cloudvm update`。确认可以丢弃这些修改时才使用 `cloudvm update -Force`。

**服务启动失败**

执行 `cloudvm logs -Tail 80` 查看错误日志；必要时执行 `cloudvm status` 检查端口和 PID。

## 相关文档

- 首次连接与凭据配置：[快速开始](Quick-Start)
- GitHub App 创建与保险库配置：[创建 GitHub App](GitHub-App)
- 环境变量与数据目录：[配置](Configuration)
- 安全说明：[安全说明](Security)
- 常见问题：[常见问题](FAQ)
