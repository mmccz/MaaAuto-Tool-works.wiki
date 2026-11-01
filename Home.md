# MaaAuto Wiki

**MAA / MaaEnd 的 Windows 定时调度台。**
到点帮你拉起程序，让它们按你自己配好的任务列表跑完，读日志判定结果，再把结果推送到微信或 Webhook。

> 当前版本 **v2.0.0**（2026-11-01）　｜　[English](Home-EN)　｜　[下载](https://github.com/mmccz/MaaAuto-Tool-works/releases/latest)　｜　[源码仓库](https://github.com/mmccz/MaaAuto-Tool-works)

---

## ⚠️ 先看这三条（不是建议，是前提）

| # | 在哪里改 | 改成什么 | 不做会怎样 |
| --- | --- | --- | --- |
| 1 | MAA → 设置 → 启动设置 | 勾选 **「完成后退出模拟器」** | 模拟器会一直占着内存和 ADB。2.0 虽然改成从 MAA 日志判定结束，仍要求勾上：MAA 收尾干净，下一轮也不用抢同一个模拟器 |
| 2 | MaaEnd → 任务列表 | 在**最后**加一条 **「关闭程序」** 或 **「关闭模拟器」** | 少了这条，一轮的收尾信号就不完整，可能一直等到超时（默认 2 小时） |
| 3 | MaaAuto → 设置 → 路径 | 填对 `MAA.exe` 与 `MaaEnd.exe` | 点「立即执行」没反应，或只跑了其中一个 |

顺序也要对：**先改 MAA / MaaEnd，再点「立即执行」**，第一次就跑通的成功率最高。详见 [MAA 与 MaaEnd 配置](MAA与MaaEnd配置)。

---

## 从这里开始

| 我想… | 去看 |
| --- | --- |
| 装好并跑通第一次 | [快速开始](快速开始) |
| 认识三个页面、托盘、按钮 | [界面导览](界面导览) |
| 搞清楚每个设置项是干什么的（含 2.0 新增的「运行控制」） | [设置参考](设置参考) |
| 设置每天几点自动跑 | [任务与定时](任务与定时) |
| 让 MAA / MaaEnd 正确收尾 | [MAA 与 MaaEnd 配置](MAA与MaaEnd配置) |
| 升级、换通道、回退 | [更新与版本](更新与版本) |
| 现在出问题了 | [常见问题](常见问题) → [故障排查](故障排查) |
| 改代码、跑测试、发版 | [开发者指南](开发者指南) |
| 名词看不懂 | [术语表](术语表) |

英文页面：[Home](Home-EN) ｜ [Getting Started](Getting-Started) ｜ [FAQ](FAQ) ｜ [Troubleshooting](Troubleshooting) ｜ [Developer Guide](Developer-Guide)

---

## 它做什么，不做什么

MaaAuto 只是**调度外壳**，本身不含任何游戏逻辑：不改游戏、不读内存、不模拟输入序列，只做三件事——**按日程启动、驱动上游跑完、判定结果并推送**。

**2.0 起默认不再「找图点按钮」**：MAA 走**配置注入**（把当前方案的「直接开始任务」写进配置再启动），MaaEnd 走**命令行**（`--autostart --instance <实例> --quit-after-run`），结果从 MAA 的 `debug/gui.log` 与 MaaEnd 的输出判定。上游改按钮样式、换主题、改窗口尺寸都不会再让整轮挂掉；1.x 的找图点击完整保留为兼容模式（`control: "click"`）。

| 适合 | 不适合 |
| --- | --- |
| 每天固定时段挂机、希望全自动 | 需要多开、多账号批量托管 |
| 同时用 MAA 和 MaaEnd | 期望「零配置开箱即用」（仍要填两个程序路径） |
| 想在本机留痕（日志 / 推送） | 非 Windows 用户 |

---

## 版本与仓库

| 仓库 | 作用 |
| --- | --- |
| [MaaAuto-Tool-works](https://github.com/mmccz/MaaAuto-Tool-works) | **唯一仓库**：主程序（界面、定时、配置注入 / 兼容点击、日志判定、推送、更新检查、公告） |
| ↳ 目录里的 `MaaAutoInstaller/` | 安装器 / 升级器 / 卸载器 + 构建发布脚本（2026-11-01 由旧 `MaaAuto-Installer` 仓库并入） |

版本规则：大更新动 `X.Y`（`1.4.x` → `2.0.0`），小更新动 `X.Y.Z`（`2.0.0` → `2.0.1`）；2.0.0 起 `X` 段为 `2`。变更记录见 [CHANGELOG](https://github.com/mmccz/MaaAuto-Tool-works/blob/main/CHANGELOG.md)。

本项目采用 MIT 许可，与 MAA、MaaEnd 官方无关联，为第三方调度工具。
