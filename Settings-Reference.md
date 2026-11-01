# Settings Reference

What each of the seven groups does, its default, and when you actually need to touch it.

> [简体中文](设置参考) ｜ Back to [Home](Home-EN) ｜ Settings live in `config/config.json` (inside the install dir). **Do not hand-edit it while the app runs** — the app rewrites the whole file.

---

## 1. Paths

| Item | Default | Notes |
| --- | --- | --- |
| MAA path | empty | `MAA.exe`; empty skips the MAA stage |
| MaaEnd path | empty | `MaaEnd.exe`; empty skips the MaaEnd stage |
| ServerChan SendKey | empty | WeChat push, key from [sct.ftqq.com](https://sct.ftqq.com/); empty disables it |
| Webhook URL | empty | POSTs `{title, content}`; can be used together with SendKey |

When both are set the order is **MAA → MaaEnd**.

---

## 2. Process and timeouts

| Item | Default | Notes | When to change |
| --- | --- | --- | --- |
| Emulator process | `MuMuPlayer.exe` | decides whether the emulator is running | another emulator |
| PC game process | `Endfield.exe` | decides whether the PC game is running | different executable name |
| Wait for window | 60 s | time allowed for the window to appear | very slow cold starts |
| Game start | 120 s | from click to in-game | low-end machines |
| Game exit | 7200 s | longest wait for a run to end | rarely |
| Retries / interval | 3 / 30 s | retry policy after a failed match | unstable loads |
| Emulator minimum runtime | 60 s | a crash right after launch counts as failure; `0` disables | very slow emulators |

---

## 3. Vision and click

| Item | Default | Notes |
| --- | --- | --- |
| Search scope | target window | `window` = client area only; `screen` = whole screen |
| Match threshold | 0.80 | higher = stricter; lower it for misses, raise it for false hits |
| Scale range / step | 0.60–2.00 / 0.05 | covers different DPI and window sizes |
| Click mode | SendInput | real mouse click; `PostMessage` is a background message (experimental, many games ignore it) |
| Activate before click | on | brings the target to front; **when off, only background clicks are allowed** |
| Restore cursor | on | puts the mouse back afterwards |
| Click offset | 0 / 0 | pixel nudge for a consistently off-centre hit |
| Click verify | on | compares pixels before/after to confirm the click landed |
| Template dir | empty = `config/templates` | point it at your own folder |

### Two buttons

| Button | Purpose |
| --- | --- |
| Capture template | select the button on screen, save as `config/templates/*.png`; **same-name files override built-ins** and apply immediately; the dialog reports a self-check score, redo below 0.85 |
| Test match | runs one match with current settings; reports score / scale / coordinates and **does not click** |

> If "Link Start!" suddenly cannot be found after an MAA update, run "Test match" first; if the score is below the threshold, re-capture the template (MAA has changed button rendering before).

---

## 4. Foreground handling

| Mode | Behaviour | Risk |
| --- | --- | --- |
| Do nothing (default) | leaves other apps alone | none |
| Close all foreground apps | closes every visible foreground window (system processes, emulator, MAA / MaaEnd excluded) | **high**: unsaved documents are lost |
| Blacklist only | closes only listed processes, comma separated, e.g. `WeChat.exe,QQ.exe`; picker available | low |

Keep "minimise main window during tasks" on — MaaAuto's own window tends to cover MAA's buttons.

---

## 5. Schedule and push

| Item | Notes |
| --- | --- |
| Enable schedule | home page then shows "next run" |
| Times | add several, e.g. 08:00, 20:30; a given minute runs once |
| Weekdays | trigger only on selected days; none selected = every day |
| Autostart | start MaaAuto at logon |
| System notification | tray balloon on completion |
| Test button | verifies SendKey / webhook |

How the scheduler actually behaves (catch-up, de-duplication): [Tasks and Scheduling](Tasks-and-Scheduling).

---

## 6. Appearance

| Item | Options |
| --- | --- |
| Theme | follow system / light / dark |
| Accent | 8 presets + colour picker, live |
| Background image | opacity, blur (0–60), fit (cover / contain / stretch / tile) |
| UI scale | 100% / 125% / 150%, applied immediately; "Restart" rebuilds the window fully |
| Animation | page transition on/off |
| Language | Chinese / English, applied immediately |

---

## 7. General

| Item | Default | Notes |
| --- | --- | --- |
| System notification | on | success / failure / aborted balloon |
| Close to tray | on | X minimises instead of quitting |
| Kill related processes on exit | on | stops MAA / emulator when quitting |
| Auto check for updates | on | 5 s after start, in a background thread |
| Auto download and update | off | updates as soon as a new version is found; waits for a running task |
| Update channel | stable | `beta` also sees pre-releases |
| Log retention | 90 days | older `logs` folders are cleaned at start; `0` keeps everything |

---

## Other fields in the config file

`config/config.json` also holds runtime state maintained by the app — do not edit by hand: `run_count`, `last_run_time`, `window_geometry`, `tutorial_seen`, `announcements_seen`, `last_trigger_date`.

> Legacy: the pre-1.4 single time field `execute_time` is still readable, but `schedule_times` wins whenever it is present.
