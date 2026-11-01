# Glossary

> [简体中文](术语表) ｜ Back to [Home](Home-EN)

---

## Apps and ecosystem

| Term | Meaning |
| --- | --- |
| **MAA** | MaaAssistantArknights, the Arknights automation assistant — one of the tools MaaAuto schedules |
| **MaaEnd** | The Endfield automation assistant — the other scheduling target |
| **MaaAuto** | This project: a scheduling shell that launches the tools, drives them, judges the logs and reports |
| **Installer / updater** | `MaaAutoInstaller/` (inside the main repo): installs, upgrades via delta, rolls back, uninstalls |
| **Link Start!** | The start button in MAA's bottom-right corner — one matching target in click mode |
| **Start Task** | The start button at the bottom of MaaEnd |

---

## Automation (vision / clicking, compatibility mode)

> These only matter with `control: "click"`; the default config-injection mode never looks at the screen.

| Term | Meaning |
| --- | --- |
| **Template** | A PNG of a button; matching looks for that patch on screen |
| **Multi-scale matching** | Rescaling the template from 60% to 200% before matching, to cope with DPI and window size |
| **Score / similarity** | Match confidence, 0–1; a hit needs to reach the threshold (0.80 by default) |
| **Threshold** | Minimum score for a hit; lower is more permissive but also more error-prone |
| **Capture template** | Select a region on screen and save it to `config/templates/`, overriding built-ins |
| **SendInput** | Real Windows mouse input; games respond, but it occupies the cursor (restorable) |
| **PostMessage** | Background window message click; no cursor use, but many programs ignore it |
| **Click verify** | Compares pixels before/after a click to confirm it worked |
| **Foreground handling / blacklist** | What to do with other apps before a run: nothing / close all / close listed ones |
| **Keep upstreams** | `keep_upstream`: leave MAA / MaaEnd running after a run (they are closed by default) — mostly for debugging |
| **Single instance** | One MaaAuto ↔ one MAA ↔ one MaaEnd; multi-instance is unsupported |

---

## 2.0 concepts

| Term | Meaning |
| --- | --- |
| **Config injection** | Writing "run directly" and friends into MAA's active scheme before launch; restored byte for byte afterwards |
| **Log judgement** | Reading MAA's `debug/gui.log` and MaaEnd's stdout to decide the result; "cannot tell" is never treated as success |
| **Readiness gate** | MAA must show a connect/start marker within 90 s, otherwise the run fails with a hint |
| **Run control** | The settings group holding control mode, MaaEnd instance, retries, update timing and keep-upstreams |
| **First-run wizard** | Four steps: paths → tasks and instance → schedule and push → read-only checks |
| **Self-check** | Read-only tray check: paths, config folder, task queue, MaaEnd's closing task, upstream schedule conflicts |
| **Judgement rules** | `resources/log_rules.json`, updatable remotely (same channel as announcements) |

---

## Scheduling

| Term | Meaning |
| --- | --- |
| **Time slot** | One of the daily run times, e.g. 08:00, 20:30 |
| **Weekdays** | Trigger only on selected days; none selected = every day |
| **Catch-up** | If today's slot passed unrun, run once after the app starts |
| **De-duplication** | One trigger per date + minute; a manually run minute is not re-run |
| **Run count** | Total successful runs, shown on the home page |

---

## Updates

| Term | Meaning |
| --- | --- |
| **Payload** | Full program zip the updater downloads when no delta applies |
| **Delta** | Patch package with only the differences; falls back to payload on mismatch |
| **Channel** | `stable` = official releases only; `beta` = also pre-releases |
| **Rollback** | Restoring the previous files when an upgrade fails |
| **Installer version** | `installer_version` in `.maaauto.json`; the app checks a minimum |
| **Frozen contract** | Constants such as `APP_UPDATE_API` that both repos must agree on |

---

## System

| Term | Meaning |
| --- | --- |
| **UAC / elevation** | User Account Control prompt; the app carries `requireAdministrator`, one prompt per launch |
| **Scheduled task** | The `MaaAuto` entry in Windows Task Scheduler, used for autostart without UAC |
| **DPI awareness** | How a process interprets display scaling; 125% / 150% changes coordinates |
| **RDP** | Remote Desktop; a disconnected session hides windows and breaks matching |
| **`.maaauto.json`** | Install manifest in the install folder: version, installer version, source hash |
