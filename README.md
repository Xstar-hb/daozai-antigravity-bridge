# Daozai Antigravity Monitor Bridge

本仓库为岛仔（Daozai）插件 `xstar-hb.antigravity-monitor`（**Antigravity 任务监控**）的配套本机桥接器源码。

## 工作原理

- 仅在本地只读扫描 `%USERPROFILE%\.gemini\antigravity\brain\*\ .system_generated\logs\transcript.jsonl`（最近 60 分钟内活跃的会话）。
- 纯 Node.js（Node.js 18+）实现，零第三方依赖，不联网、不监听端口，仅向同目录写入 `progress.json`、日志和 PID 状态文件。
- 原子写入 `progress.json` 供岛仔插件只读展示。

## 使用方法

1. 从 Releases 下载 `AntigravityMonitor-Bridge-1.0.0-Windows.zip` 并解压到固定目录（如 `D:\Daozai\antigravity-bridge\`）。
2. 双击 `bridge\setup-bridge.cmd`（按提示选择是否静默自启，自动启动桥接并把 `progress.json` 路径复制到剪贴板）。
3. 回到岛仔「设置 → Antigravity 任务监控 → 授权数据源」，按 `Ctrl+V` 选择 `progress.json`。

## 命令行手动启停

```powershell
node .\bridge\bridge.js         # 常驻运行，每 3 秒增量刷新 progress.json
node .\bridge\bridge.js --once  # 只采集一次并退出
```

日常管理可使用 `bridge\` 目录下的 `start-bridge.cmd`、`stop-bridge.cmd`、`enable-startup.cmd`、`disable-startup.cmd`。移动或删除目录前，请先运行 `disable-startup.cmd`。

## 许可证

MIT License，见 [LICENSE](LICENSE)。
