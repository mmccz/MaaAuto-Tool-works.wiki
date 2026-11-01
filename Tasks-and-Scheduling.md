# Tasks and Scheduling

One loop: **start on schedule → drive the upstreams → judge the logs → wrap up and push**. 2.0 clicks no buttons and reads no screen by default; this page covers when it runs, what happens, and where logs go.

> [简体中文](任务与定时) ｜ Back to [Home](Home-EN)

---

## Lifecycle of one run

```
time reached / "Run now" pressed
   │
   ├─ apply foreground policy (default: touch nothing)
   ├─ write "run the queue directly" into MAA's active scheme (and mute its update/announcement popups) → launch MAA
   ├─ readiness gate: no "connecting to emulator / Index 0, Type / LinkStartWithTasks" within 90 s → fail with a hint
   ├─ tail MAA's debug\gui.log → all done / partially failed / emulator unreachable / no tasks / timeout / stopped
   ├─ close MAA and restore its config byte for byte
   ├─ launch MaaEnd with --autostart --instance <name> --quit-after-run → judge its stdout
   ├─ teardown: close MaaEnd → close the Hypergryph launcher Games.exe (skipped with `keep_upstream`)
   ├─ push result (ServerChan / webhook / system notification)
   └─ write log, run count +1
```

Any failing step is retried by error class (30 / 60 / 120 s backoff, with a circuit breaker after repeated identical failures). A final failure still wraps up: MAA's config is restored, a failed `task.log` is written and a failure notification is pushed (click mode also saves a screenshot).

> Compatibility mode (`control: "click"`) has no injection or judgement steps — it keeps the 1.x flow: launch → find and click → wait for the process to exit → wrap up.

---

## How the schedule works

| Rule | Behaviour |
| --- | --- |
| Times | Settings → Schedule & push → add times, e.g. 08:00, 20:30 |
| Weekdays | triggers only on ticked days; none ticked = every day |
| Polling | the app checks the clock every 10 s |
| De-duplication | one trigger per "date + HH:mm"; a minute already run manually is not run again by the scheduler |
| Catch-up | if today's slot passed and was never run, it runs once after start |
| Enable schedule off | no automatic triggers at all; manual runs unaffected |

> Catch-up is deliberate: booting at 23:00 still gets you the 20:00 run. If you do not want that, turn the schedule off and run manually.

---

## Manual run and stop

| Action | Notes |
| --- | --- |
| ▶ Run now | starts immediately; the button becomes "■ Stop task" |
| ■ Stop task | aborts within 1 s of the long loops; cleans up child processes it started |
| Tray → Stop | same as "Stop task" |
| Tray → Restart | restarts the app (useful after changing UI scale or if the UI is stuck) |

An abort is reported as "aborted", not "failed", in both notifications and logs.

---

## Logs

```
<install dir>\logs\<year>\<month>\<day>\run_<N>_<HHMMSS>\task.log
```

- Failures leave a screenshot `find_fail_*.png` in the same folder;
- The home log panel shows up to 2000 lines; it never deletes files;
- "About → Export logs" bundles everything — the single most useful attachment for a bug report;
- Retention is controlled by Settings → General → Log retention (90 days, `0` keeps everything).

---

## Push notifications

| Channel | Content |
| --- | --- |
| ServerChan | WeChat message with the full task log |
| Generic webhook | POST `{"title": "...", "content": "..."}` — works with Bark / Gotify / WeCom / DingTalk / Feishu |
| System notification | tray balloon with the conclusion only (success / failure / aborted) |

A failed push **never affects the task**; the reason is written to the log. Use the Test button after configuring.

---

## Autostart

| Install form | Mechanism | How to check |
| --- | --- | --- |
| Installed build | scheduled task `MaaAuto` (at logon, highest privileges — hence no UAC) | `schtasks /Query /TN MaaAuto /V /FO LIST` |
| From source | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` value `MaaAuto` | `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v MaaAuto` |

The installed build must use a scheduled task: `MaaAuto.exe` carries a `requireAdministrator` manifest and a Run key cannot launch an elevated program. Old Run keys are migrated on upgrade, and turning the switch off deletes the task.

If it does not start at logon, see [Troubleshooting](Troubleshooting).

---

## Handshake with MAA / MaaEnd

MaaAuto decides "the other side finished" from two signals:

1. **the emulator exits** — only happens when MAA has "exit emulator when finished" enabled;
2. **MaaEnd closes itself** — the last task "Close program" / "Close emulator".

Neither is optional. Details: [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup).
