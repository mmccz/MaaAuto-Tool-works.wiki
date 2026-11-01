# Settings Reference

What each of the eight groups does, its default, and when you actually need to touch it.

> [简体中文](设置参考) ｜ Back to [Home](Home-EN) ｜ Settings live in `config/config.json` (inside the install dir). **Do not hand-edit it while the app runs** — the app rewrites the whole file.

---

## 1. Paths

| Setting | Default | Notes |
| --- | --- | --- |
| MAA path | empty | `MAA.exe`; empty skips the MAA stage |
| MaaEnd path | empty | `MaaEnd.exe`; empty skips the MaaEnd stage |
| ServerChan SendKey | empty | WeChat push, from [sct.ftqq.com](https://sct.ftqq.com/); empty = no push |
| Webhook URL | empty | Custom HTTP endpoint, POSTs `{title, content}`; can be combined with SendKey |

With both paths set the order is **MAA → MaaEnd**; leaving both empty is an error.

---

## 2. Run control (new in 2.0)

| Setting | Default | Notes |
| --- | --- | --- |
| Control mode | Config injection | "Inject" writes MAA's config before launch (recommended); "Click" is the 1.x find-and-click path (compatibility mode) |
| MaaEnd instance | empty = last used | Passed as `--autostart --instance <name>`; pick the right one when MaaEnd holds several instances |
| Stage retries | 3 / 30 s | Classified backoff (30 / 60 / 120 s); repeated identical failures trip a circuit breaker |
| Update timing | Between two runs | A new version never interrupts the current run; after a failure auto-retry pauses for 24 hours |
| Keep upstreams | off | off = each stage closes its own process; on = keep them for debugging (minimised) |
| Game launcher process | `Games.exe` | Tree-killed (`taskkill /F /T`, children included) when the MaaEnd stage ends; `Launcher.exe` is the bootstrap — do not list it; empty = leave it alone |

> The matching/clicking group only appears when control mode is "Click"; values you already have are kept and restored when you switch back.

---

## 3. Process & timeouts

| Setting | Default | Notes | When to change |
| --- | --- | --- | --- |
| Emulator process | `MuMuPlayer.exe` | Used to tell whether the emulator is running | another emulator (LDPlayer, BlueStacks…) |
| Game process | `Endfield.exe` | Used to tell whether the game is running | different executable name |
| Window timeout | 60 s | How long to wait for a window after launch | very slow cold starts |
| Game start timeout | 120 s | From launch to in-game | low-end machines |
| Game exit timeout | 7200 s | Maximum wait for one session | usually leave it |
| Retries / interval | 3 / 30 s | Retry policy for matching (click mode only) | flaky network/loading |
| Min emulator runtime | 60 s | An emulator that dies sooner counts as failure (`0` = off) | very slow emulators |

---

## 4. Matching & clicking (compatibility mode)

> This group only appears when control mode is "Click". The default config-injection mode never looks at the screen, so an upstream redesign cannot break it; if injection ever misbehaves you can switch back to clicking from the Self-check window.

| Setting | Default | Notes |
| --- | --- | --- |
| Search scope | Target window | `window` = client area only; `screen` = whole screen |
| Match threshold | 0.80 | Higher = stricter |
| Scale range / step | 0.60–2.00 / 0.05 | Covers DPI and window-size differences |
| Click mode | SendInput | Real mouse click; `PostMessage` sends background messages (experimental, many games ignore it) |
| Activate before click | on | Brings the target forward first; **when off only background clicks are allowed** |
| Restore cursor | on | Puts the mouse back afterwards |
| Click offset | 0 / 0 | Hit-point nudge in pixels |
| Click verification | on | Compares pixels afterwards to confirm the click worked |
| Template folder | empty = `config/templates` | Point at your own templates |

### The two buttons

| Button | What it does |
| --- | --- |
| Capture template | Select the button region and save it into `config/templates/*.png`; **same-name files override the bundled ones** and apply at once. The dialog reports a self-check score — re-capture below 0.85 |
| Test match | Runs one match with the current settings; reports score / scale / coordinates and **never clicks** |

> If "Link Start!" suddenly stops matching after a MAA update, run "Test match" first and re-capture when the score is below the threshold. This only affects click mode.

---

## 5. Foreground handling

| Mode | Notes | Risk |
| --- | --- | --- |
| Do nothing (default) | Leaves other programs alone | none |
| Close all foreground apps | Closes every visible foreground window except system processes, the emulator and MAA / MaaEnd | **high**: unsaved documents are lost |
| Close blacklist only | Closes only listed processes (comma separated, e.g. `WeChat.exe,QQ.exe`); can be picked from a process list | low |

Keep "minimise main window during runs" on — MaaAuto's own window can cover MAA's buttons (especially in click mode).

---

## 6. Schedule & push

| Setting | Notes |
| --- | --- |
| Enable schedule | Shows "Next run" on the home page |
| Time slots | Multiple times (e.g. 08:00, 20:30); one run per minute at most |
| Weekdays | Only these days trigger; none selected = every day |
| Start with Windows | Launches MaaAuto at sign-in |
| System notification | Tray balloon when a run ends |
| Test push | The "Test" button verifies SendKey / webhook |

Catch-up and de-duplication rules: [Tasks and Scheduling](Tasks-and-Scheduling).

---

## 7. Appearance

| Setting | Options |
| --- | --- |
| Theme | system / light / dark |
| Accent colour | 8 presets + colour picker, immediate |
| Background image | opacity, blur (0–60), fit mode (fill / contain / stretch / tile) |
| UI scale | 100% / 125% / 150%, applies instantly; the "Restart" button rebuilds the window |
| Animations | page transition switch |
| Language | 中文 / English, applies instantly |

---

## 8. General

| Setting | Default | Notes |
| --- | --- | --- |
| System notifications | on | tray balloons for success / failure / aborted |
| Close to tray | on | the X minimises instead of quitting |
| Close related processes on exit | on | also closes MAA / the emulator on exit |
| Auto check for updates | on | background check 5 s after start |
| Auto download and install | off | installs new versions by itself; waits for a running task to finish |
| Update channel | stable | `beta` includes pre-releases |
| Log retention (days) | 90 | older `logs` folders are cleaned at start; `0` = keep everything |
| Re-run wizard / Self-check | — | two 2.0 buttons to reopen the read-only checks at any time |

---

## What else is in the config file

`config/config.json` also holds runtime fields maintained by the app (do not hand-edit): `run_count`, `last_run_time`, `last_trigger_key`, `window_geometry`, `tutorial_seen`, `announcements_seen`, `setup_wizard_seen`, `config_version`.

> **Old configs are migrated in place** (`config_version` 4): the pre-1.4 single-time field `execute_time` is still read (when `schedule_times` exists it wins); users who tuned the vision settings keep click mode (`control: "click"`).
