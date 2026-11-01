# MaaAuto Wiki (English)

**A Windows scheduler for MAA and MaaEnd.**
It launches the tools on schedule, lets them finish the task queue you already configured, judges the outcome from their logs, and pushes the result to WeChat or a webhook.

> Version **v2.0.0** (2026-11-01)　｜　[简体中文](Home)　｜　[Download](https://github.com/mmccz/MaaAuto-Tool-works/releases/latest)　｜　[Source](https://github.com/mmccz/MaaAuto-Tool-works)

---

## ⚠️ Read these three first (preconditions, not suggestions)

| # | Where | Set it to | If you skip it |
| --- | --- | --- | --- |
| 1 | MAA → Settings → Startup settings | **"Quit emulator when finished"** | The emulator keeps holding memory and ADB. 2.0 judges the end from MAA's log instead, but the switch is still required: MAA finishes cleanly and the next round does not fight over the same emulator |
| 2 | MaaEnd → task list | Add **"Close program"** or **"Close emulator"** as the **last** task | The end-of-round signal is incomplete and a run can wait until the timeout (2 hours by default) |
| 3 | MaaAuto → Settings → Paths | Correct `MAA.exe` and `MaaEnd.exe` | "Run now" does nothing, or only one of them runs |

Order matters too: **fix MAA / MaaEnd first, then press "Run now"** — that is what makes the first run succeed. Details: [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup).

---

## Start here

| I want to… | Go to |
| --- | --- |
| install and get one successful run | [Getting Started](Getting-Started) |
| understand the three pages, tray and buttons | [Interface Tour](Interface-Tour) |
| know what every setting does (including the 2.0 "Run control" group) | [Settings Reference](Settings-Reference) |
| schedule daily runs | [Tasks and Scheduling](Tasks-and-Scheduling) |
| make MAA / MaaEnd wrap up properly | [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup) |
| update, switch channels, roll back | [Updates and Versions](Updates-and-Versions) |
| something is broken right now | [FAQ](FAQ) → [Troubleshooting](Troubleshooting) |
| change code, run tests, publish a release | [Developer Guide](Developer-Guide) |
| a term is unclear | [Glossary](Glossary) |

Chinese pages: [首页](Home) ｜ [快速开始](快速开始) ｜ [常见问题](常见问题) ｜ [故障排查](故障排查) ｜ [开发者指南](开发者指南)

---

## What it is, and what it is not

MaaAuto is only a **scheduling shell**. It contains no game logic: it does not modify the game, read memory, or replay input sequences. It does exactly three things — **start on schedule, drive the upstreams, judge and report the result**.

**Since 2.0 clicking is no longer the default**: MAA is driven by **config injection** ("run directly" written into the active scheme before launch) and MaaEnd from the **command line** (`--autostart --instance <name> --quit-after-run`); the outcome is judged from MAA's `debug/gui.log` and MaaEnd's stdout. Upstream redesigns, themes and window resizes can no longer break a run; the 1.x vision/click path is kept as a compatibility mode (`control: "click"`).

| Good fit | Not a fit |
| --- | --- |
| Fixed daily sessions you want fully automated | Multi-instance / multi-account farming |
| Using MAA and MaaEnd side by side | Zero-config "just works" (two paths must be set) |
| Wanting local logs and push reports | Non-Windows users |

---

## Repos and versioning

| Repo | Role |
| --- | --- |
| [MaaAuto-Tool-works](https://github.com/mmccz/MaaAuto-Tool-works) | **The only repo**: app (UI, scheduler, config injection / compatibility clicking, log judgement, push, update check, announcements) |
| ↳ `MaaAutoInstaller/` inside it | Installer / updater / uninstaller + release tooling (merged from the old `MaaAuto-Installer` repo on 2026-11-01) |

Versioning: big changes bump `X.Y` (`1.4.x` → `2.0.0`), small ones bump `X.Y.Z` (`2.0.0` → `2.0.1`); since 2.0.0 the `X` segment is `2`. See [CHANGELOG](https://github.com/mmccz/MaaAuto-Tool-works/blob/main/CHANGELOG.md).

MIT licensed. Not affiliated with the MAA or MaaEnd projects — this is a third-party scheduler.
