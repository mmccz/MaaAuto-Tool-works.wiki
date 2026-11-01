# Troubleshooting

Order: what to do first → symptom table → deep dives.

> [简体中文](故障排查) ｜ Back to [Home](Home-EN)

---

## Do these three things first

1. **Read the home log** — the first red / error line is usually the root cause;
2. **Open the run folder**: `logs\<year>\<month>\<day>\run_<N>_<HHMMSS>\task.log`; failures leave `find_fail_*.png` next to it;
3. **About → Export logs** and keep the archive — far more useful than a description.

---

## Symptom table

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Run now" does nothing | wrong paths / schedule off / MAA has no "exit emulator when finished" | verify paths, read the first error |
| Stuck at "waiting for window" | wrong process name, slow start, UAC blocked | re-pick the process; raise the window timeout |
| "Template missing" | template deleted or renamed | restore the built-in or re-capture |
| "Window not visible" | minimised / off-screen / RDP disconnected | restore the window; avoid disconnected RDP |
| Low "Test match" score | MAA/MaaEnd redesign, language or scaling changed | re-capture, lower threshold, check UI language |
| MAA starts but the tasks never begin | no tasks in the scheme / blocked by an update prompt / no readiness marker within 90 s | read `<MAA dir>\debug\gui.log`; make sure tasks are ticked; switch to click mode if needed |
| "MAA is already running" | 2.0 drives MAA by writing its config and will not take over a running instance | quit MAA (including the tray icon), or switch to click mode |
| Result is "cannot tell" | the upstream changed its closing wording | judgement rules update remotely; restart MaaAuto, and export logs if it persists |
| Hit but the click does not land (click mode only) | window covered, focus not obtained, game ignores background messages | enable "activate before click" and "click verify"; keep main window minimised |
| "Emulator failed to start" | emulator crashes instantly, ADB broken, wrong process name | start it manually once; verify the name |
| Emulator not closed after a run | MAA "exit emulator when finished" not enabled | see [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup) |
| Every run waits the full 2 hours | MaaEnd lacks the final "close program / close emulator" task, or it is misplaced | append it at the end |
| Nothing starts at logon | boot task blocked by security software or policy | `schtasks /Query /TN MaaAuto`; toggle the switch to recreate |
| No push notification | wrong SendKey / webhook or no network | use the Test button |
| Unreadable dialogs in dark theme | 1.4.5 and earlier | update to 1.4.6+ |
| Window larger than the screen | high DPI or small display | set UI scale to 100%, or remove `window_geometry` |
| Update fails | network, outdated installer, leftover `config/.upgrading` | retry; install the full package; delete the leftover |
| Crashes at start with no log | runtime environment (Store Python, folder permissions) | use python.org Python, or switch to the installer build |

---

## Deep dive: matching fails (click mode only)

```
Settings → Vision & click → Test match
        │ score ≥ threshold → matching is fine, look at clicking / windows
        │ score < threshold → template mismatch
        ▼
   Capture template (button only) → config/templates/ → test again
        │ still low → try another UI language/theme, widen the scale range
```

Also:

- `search_scope` defaults to the target window's client area, so a fully covered window fails too;
- a custom `template_dir` has the highest priority — make sure no stale template lives there;
- with the from-source build, `py diagnose.py` prints physical resolution, DPI awareness, matching parameters and template origin/size.

---

## Deep dive: clicks have no effect (click mode only)

| Check | Expected |
| --- | --- |
| target window visible and not minimised | yes |
| "activate before click" | on (unless you deliberately use background clicks) |
| click mode | SendInput; PostMessage only works for a few programs |
| "click verify" | on — the log states whether pixels changed |
| hit slightly off | adjust "click offset" |
| other windows stealing focus | close software that pops focus (IMEs, chat notifications) |

---

## Deep dive: autostart fails

```powershell
# installed build: scheduled task
schtasks /Query /TN MaaAuto /V /FO LIST

# from source: registry
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v MaaAuto
```

- Task exists but "Last Run Result" is not `0x0` → usually blocked by security software; whitelist it;
- Task missing → toggle "autostart" off and on to recreate it;
- Logon tasks disabled by group policy → start manually, or create your own Task Scheduler entry.

---

## Deep dive: update failures

| Symptom | Fix |
| --- | --- |
| Updated but will not start | delete `config/.upgrading`; read `logs/upgrading.log` |
| "Last upgrade failed" popup | read `config/upgrade_failed.flag`, then check for updates again |
| Stuck downloading | change network / proxy, or install the full package |
| "Installer too old" | install the full package over the current install |
| Settings lost after update | should not happen; make sure you did not uninstall and install elsewhere |

Updates can be retried; failures roll back to the previous state.

---

## What to include in an issue

```text
MaaAuto version:
Windows version and display scaling:
MAA / MaaEnd version:
Emulator and process name:
Does "Test match" hit (what score):
First error line in the home log:
Exported log bundle (About → Export logs):
Steps to reproduce:
```

The bundle saves you from copying logs by hand.
