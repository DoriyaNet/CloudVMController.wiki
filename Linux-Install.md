# Linux 一键安装

安装脚本适用于常见的 x86_64 / ARM64 Linux 发行版，使用 Bash、`curl` 或 `wget`、`tar`，默认安装到当前用户目录，不需要 root 权限。

## 从仓库安装

在仓库根目录执行：

```bash
bash install.sh
```

安装完成后会注册 `cloudvm` 快捷指令，默认启动服务，但**不会自动打开浏览器**。在终端执行 `cloudvm` 会进入全屏 TUI 菜单。远程服务器建议继续阅读 [创建 GitHub App](GitHub-App)。

如果希望安装但不立即启动：

```bash
bash install.sh --no-start
```

## 从 GitHub 一键安装

没有克隆仓库时，可以直接运行：

```bash
curl -fsSL https://raw.githubusercontent.com/DoriyaNet/CloudVMController/main/install.sh | bash
```

这种方式会把项目安装到 `~/.local/share/cloudvmcontroller/app`，并使用 GitHub 压缩包更新。

## 安装脚本会做什么

- 检查系统中是否存在 Node.js 20+。
- 如果没有合格版本，下载官方 Linux 便携版 Node.js，并校验 SHA256。
- 从本地项目或 GitHub 下载应用文件。
- 执行 `npm ci`，失败时回退到 `npm install`。
- 创建 `cloudvm` 快捷指令并加入用户 PATH。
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
| `cloudvm logs` | 查看日志，`--tail N` 指定行数，`--follow` 持续输出 |
| `cloudvm env list/get/set/unset` | 查看或修改 `.env` |
| `cloudvm update` | 更新软件、启动脚本并重新安装依赖 |
| `cloudvm version` | 查看应用与脚本版本 |
| `cloudvm help` | 显示帮助 |

常用选项：

- `--no-restart`：更新完成后不自动重启服务。
- `--force`：更新时强制覆盖本地修改；会丢弃安装目录中的未提交改动。
- `--proxy <url>`：GitHub 下载代理，例如 `http://127.0.0.1:7890`。

## 更新模式

安装脚本会根据安装目录判断更新方式：

- **Git 模式**：从现有 Git 仓库安装时使用 `git pull --ff-only` 更新。存在未提交修改时会拒绝更新，除非使用 `--force`。
- **压缩包模式**：从 GitHub 一键安装时下载 `main` 分支压缩包，替换 `public`、`server`、`tests`、`scripts` 和根目录文件，同时保留 `data/` 与 `.env`。

`cloudvm update` 会重新安装依赖，并在更新前停止服务、更新后自动重启。

如果服务正在运行但不是由 `cloudvm` 启动，`cloudvm update` 会拒绝执行；请先手动停止该进程。

菜单中的「更新软件（含脚本）」会同时同步启动脚本。`cloudvm update-script` 仅作为单独修复 `cloudvm.sh` / `install.sh` 的高级命令保留。

如果 GitHub 下载需要代理，可以使用：

```bash
cloudvm update --proxy http://127.0.0.1:7890
```

也可以设置环境变量 `CLOUDVM_PROXY`、`HTTPS_PROXY` 或 `HTTP_PROXY`。安装脚本同样支持 `--proxy`。

## 安装位置

| 路径 | 内容 |
| --- | --- |
| `~/.local/share/cloudvmcontroller/app` | 一键安装的应用目录（从仓库安装时则为仓库目录） |
| `~/.local/share/cloudvmcontroller/bin/cloudvm.sh` | cloudvm 命令脚本 |
| `~/.local/bin/cloudvm` | 快捷指令入口 |
| `~/.config/cloudvmcontroller/config.env` | 安装目录、Node 路径、更新模式 |
| `~/.local/share/cloudvmcontroller/logs` | 服务 stdout / stderr 日志 |
| `~/.local/share/cloudvmcontroller/run/cloudvm.pid` | 由 `cloudvm` 启动的进程 PID |
| `~/.local/share/cloudvmcontroller/runtime` | 需要时下载的便携版 Node.js |
| `~/.local/share/cloudvmcontroller/install.sh` | 安装脚本副本 |
| `~/.local/share/cloudvmcontroller/app/.env` | 环境变量文件；安装时创建 |

从仓库安装时，应用数据仍保存在仓库的 `data/` 目录。

## 安装选项

```bash
bash install.sh \
  --install-dir "$HOME/apps/CloudVMController" \
  --no-start \
  --no-path
```

| 选项 | 说明 |
| --- | --- |
| `-d, --install-dir <path>` | 自定义安装目录 |
| `--branch <name>` | Git 分支，默认 `main` |
| `--repo <owner/repo>` | GitHub 仓库 |
| `--no-start` | 安装完成后不启动服务（`--no-launch` 仍兼容） |
| `--no-path` | 不修改 `.profile` / `.bashrc` / `.zshrc` |
| `--skip-deps` | 跳过 `npm` 依赖安装 |
| `--force` | 下载失败时不回退到已有安装，直接报错 |
| `--proxy <url>` | 下载 Node.js / GitHub 时使用代理 |
| `--env KEY=VALUE` | 安装时写入或覆盖 `.env`，可重复；`-e` 同义 |

## 运行方式

`cloudvm start` 会在后台启动 Node 服务，日志写入 `~/.local/share/cloudvmcontroller/logs`，PID 写入 `run/cloudvm.pid`。优先使用 `setsid` 脱离终端，没有时使用 `nohup`。

当前没有注册 systemd 服务。机器重启后需要再次执行 `cloudvm start`，或自行把该命令加入登录启动项。

## WSL

在 WSL 中可以直接使用同一安装脚本。脚本会安装 Linux 版 Node.js，而不是使用 Windows 的 Node.js。TUI 菜单和启动服务不会自动打开浏览器；只有显式执行 `cloudvm open` 时才会尝试调用 `wslview` 或打印地址。

## 卸载

目前没有自动卸载命令。手动卸载时：

1. 执行 `cloudvm stop`。
2. 从 `.profile` / `.bashrc` / `.zshrc` 删除 `# >>> cloudvm >>>` 到 `# <<< cloudvm <<<` 之间的内容。
3. 删除 `~/.local/bin/cloudvm`、`~/.local/share/cloudvmcontroller` 和 `~/.config/cloudvmcontroller`。
4. 如果安装目录是 Git 仓库，不要删除仓库；一键安装的默认应用目录可以一并删除。
5. 如需彻底清理应用数据，再删除对应安装目录下的 `data/`。

删除 `data/` 会同时删除加密设置和本地密钥，操作前请确认不再需要已保存的凭据。

## 故障排查

**运行 `cloudvm` 提示找不到命令**

执行 `source ~/.bashrc`、`source ~/.zshrc` 或重新登录终端。也可以直接运行 `~/.local/bin/cloudvm`。

**Node.js 下载失败**

手动安装 Node.js 20+ 后重新运行 `install.sh`。也可以使用 `--proxy` 或设置 `HTTPS_PROXY`。

**端口被占用**

运行 `cloudvm` 进入「环境变量管理 → 基础连接 → 端口 PORT」，或执行 `cloudvm env set PORT=8080`，然后执行 `cloudvm restart`。

**更新提示存在未提交的修改**

先提交或暂存安装目录中的修改，再运行 `cloudvm update`。确认可以丢弃这些修改时才使用 `cloudvm update --force`。

**服务启动失败**

执行 `cloudvm logs --tail 80` 查看错误日志；必要时执行 `cloudvm status` 检查端口和 PID。

## 相关文档

- Windows 安装：[Windows 一键安装](Windows-Install)
- 首次连接与凭据配置：[快速开始](Quick-Start)
- GitHub App 创建与保险库配置：[创建 GitHub App](GitHub-App)
- 环境变量与数据目录：[配置](Configuration)
- 安全说明：[安全说明](Security)
- 常见问题：[常见问题](FAQ)
