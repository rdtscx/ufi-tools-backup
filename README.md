# UFI-TOOLS（镜像备份）

面向某兴随身 WiFi（F50 / U30 Air）及展锐、紫光平台 Android 设备的多功能管理与扩展工具，提供信号监控、系统控制、短信转发、AT 命令终端与插件商店。

本仓库是 [kanoqwq/UFI-TOOLS](https://github.com/kanoqwq/UFI-TOOLS) 的个人镜像备份：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游默认分支同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个 Release 的全部可下载文件（APK、桌面安装包、iOS / HarmonyOS 包、校验清单等）都镜像到本仓库对应 Release，只增不删；页面只展示可安装包，下载直链全部指向本仓库。
- **下载站**：根目录 `index.html` 从本仓库的 `releases.json` 读取版本信息，所有下载直链指向本仓库，即使上游仓库被删除，这里的下载链接依然有效。

## 访问

- 下载站：<https://rdtscx.github.io/ufi-tools-backup/>
- 镜像仓库：<https://github.com/rdtscx/ufi-tools-backup>
- 上游仓库：<https://github.com/kanoqwq/UFI-TOOLS>

## 分支说明

上游默认分支 `http-server-version` 为完整版（Full），`main` 分支为精简版（PE）。本仓库跟随上游默认分支镜像完整版；PE 源码在上游另一分支，未单独镜像。

## 手动同步

可在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 许可

跟随上游项目的许可声明：MIT，详见上游仓库的 `LICENCE`。
