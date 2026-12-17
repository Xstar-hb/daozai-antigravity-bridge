# Daozai Antigravity Monitor Bridge

本仓库为岛仔（Daozai）插件 `xstar-hb.antigravity-monitor`（**Antigravity 任务监控**）的配套本机桥接器源码。

## 隐私与读取范围

- **读取什么**：仅在本机只读扫描 `%USERPROFILE%\.gemini\antigravity\brain\<会话ID>\.system_generated\logs\transcript.jsonl`（最近 60 分钟内有更新的会话）。不联网、不监听端口、不修改任何 Antigravity 文件。
- **默认脱敏输出**：默认仅向 `progress.json` 输出匿名会话短编号（如 `会话 a1b2c3d4`）、状态、阶段、步骤数（`done`/`total`）、模型与推理等级、上下文占比（`%`）、Token 计数、估算速率与耗时；**默认不输出用户提问文本、焦点文本、项目目录名或子代理角色文本**。
- **可选开启会话文字**：如需在岛仔中查看截短后的提问标题与焦点文字，请显式传入 `--include-text`（或设置环境变量 `DAOZAI_AG_INCLUDE_TEXT=1`，或在运行 `setup-bridge.cmd` 时手动输入 `Y`）。
- **快照存在哪里**：保存在桥接器同目录的 `bridge\progress.json`（连同 `bridge\bridge.pid` 与 `bridge\bridge.log`）。

## 使用方法（无需 PowerShell，不绕过执行策略，默认不自启）

本机需已安装 **Node.js 18 或更高版本**，零第三方依赖。

1. 从 Releases 下载 `AntigravityMonitor-Bridge-1.0.1-Windows.zip` 并解压到固定目录（如 `D:\Daozai\antigravity-bridge\`）。
2. 双击 `bridge\setup-bridge.cmd`（纯 `node.exe` 启动，默认仅输出状态与数字、**默认不配置开机自启**），脚本会后台启动桥接并把 `progress.json` 路径复制到剪贴板。
3. 在岛仔「设置 → Antigravity 任务监控 → 授权数据源」选择该 `progress.json`（按 `Ctrl+V` 粘贴路径）。

### 命令行手动启停

```powershell
node .\bridge\bridge.js                 # 前台运行（默认脱敏模式），Ctrl+C 停止
node .\bridge\bridge.js --include-text  # 前台运行（显式开启会话文字）
node .\bridge\bridge.js --once          # 仅采集一次并退出
node .\bridge\bridge.js --start         # 后台启动（等同双击 start-bridge.cmd）
node .\bridge\bridge.js --stop          # 仅向本目录桥接 PID+token 发停止信号（等同 stop-bridge.cmd）
node .\bridge\bridge.js --status        # 查看运行状态（等同 status-bridge.cmd）
```

> **安全停止机制**：`--stop` 不会按命令行模糊匹配或强杀进程，而是把 `bridge.pid` 中记录的精确 `pid` 与随机 `token` 写入 `stop.request`，由本桥接进程自查匹配后自行收尾退出。

### 可选：手动配置开机自启（默认关闭）

如需登录 Windows 时无窗口自动启动，可按 `Win+R` 打开 `shell:startup`，手动为 `bridge\launch.vbs` 创建一个快捷方式（直接由 `wscript.exe` 调用 `node.exe "bridge.js"`，不涉及 PowerShell）。

### 停用与清理快照

**停用或卸载岛仔插件不会自动停掉后台桥接进程。** 如需彻底停用并清理：

1. 运行 `bridge\stop-bridge.cmd`（或 `node .\bridge\bridge.js --stop`）停止桥接进程；
2. 若曾手动添加开机快捷方式，从 `shell:startup` 删除对应快捷方式；
3. 删除 `bridge\progress.json`、`bridge\bridge.log` 或整个解压目录。

## 许可证

MIT License，见 [LICENSE](LICENSE)。
