# MaaAuto Wiki (English)

**A Windows scheduler for MAA and MaaEnd.**
It launches the tools on schedule, clicks "Link Start!" / "Start Task" via image matching, waits for the game to exit, then pushes the result to WeChat or a webhook.

> Version **v1.4.6** (2026-11-01)　｜　[简体中文](Home)　｜　[Download](https://github.com/mmccz/MaaAuto-Tool-works/releases/latest)　｜　[Source](https://github.com/mmccz/MaaAuto-Tool-works)

---

## ⚠️ Read these three first

| # | Where | What to do | If you skip it |
| --- | --- | --- | --- |
| 1 | MAA → Settings → Startup | Enable **"Exit emulator when finished"** | The emulator never closes, MaaAuto never sees the exit signal, later stages and the next run fail |
| 2 | MaaEnd → Task list | Append **"Close program"** or **"Close emulator"** as the **last** task | MaaAuto cannot tell MaaEnd finished and waits until timeout (2 hours by default) |
| 3 | MaaAuto → Settings → Paths | Set `MAA.exe` and `MaaEnd.exe` correctly | "Run now" does nothing, or only one stage runs |

Order matters too: **configure MAA / MaaEnd first, then press "Run now"**. See [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup).

---

## Where to go

| I want to… | Page |
| --- | --- |
| install and get one successful run | [Getting Started](Getting-Started) |
| learn the three pages, tray, buttons | [Interface Tour](Interface-Tour) |
| understand every setting | [Settings Reference](Settings-Reference) |
| schedule a daily run | [Tasks and Scheduling](Tasks-and-Scheduling) |
| make MAA / MaaEnd finish cleanly | [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup) |
| update, switch channel, roll back | [Updates and Versions](Updates-and-Versions) |
| something is broken | [FAQ](FAQ) → [Troubleshooting](Troubleshooting) |
| change code, run tests, cut a release | [Developer Guide](Developer-Guide) |
| don't know a term | [Glossary](Glossary) |

Chinese pages: [首页](Home) ｜ [快速开始](快速开始) ｜ [常见问题](常见问题) ｜ [故障排查](故障排查) ｜ [开发者指南](开发者指南)

---

## What it is, and what it is not

MaaAuto is only a **scheduling shell**. It contains no game logic: it does not modify the game, read memory, or replay input sequences. It does exactly three things — **start on schedule, find and click, watch processes**.

| Good fit | Not a fit |
| --- | --- |
| unattended daily runs at fixed times | multi-instance / multi-account hosting |
| using both MAA and MaaEnd | "zero-config out of the box" (two paths still required) |
| wanting local logs and push notifications | non-Windows users |

---

## Repos and versioning

| Repo | Role |
| --- | --- |
| [MaaAuto-Tool-works](https://github.com/mmccz/MaaAuto-Tool-works) | Main app: UI, scheduler, vision, push, update check |
| [MaaAuto-Installer](https://github.com/mmccz/MaaAuto-Installer) | Installer / updater / uninstaller + release tooling |

Versioning: big changes bump `X.Y` (1.4.x → 1.5.0), small ones bump `X.Y.Z` (1.4.5 → 1.4.6); both repos stay in sync. See [CHANGELOG](https://github.com/mmccz/MaaAuto-Tool-works/blob/main/CHANGELOG.md).

MIT licensed. Not affiliated with the MAA or MaaEnd projects — this is a third-party scheduler.
