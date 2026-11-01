# FAQ

Short answers first; expanded topics link to their pages.

> [简体中文](常见问题) ｜ Back to [Home](Home-EN)

---

## Install and launch

**Q Every launch shows UAC — is the install broken?**
No. The app manipulates other processes' windows and sends input, so the executable carries a `requireAdministrator` manifest. **One prompt per launch** is expected. (Installing itself does not need admin.)

**Q Double-click does nothing / window flashes and disappears?**
Check for a dated folder under `logs\` first; with the from-source build, check that you are not using Microsoft Store Python. The installed build usually does not behave like this.

**Q Antivirus flags it / blocks the autostart task?**
Automation tools are often false-positived. Whitelist `MaaAuto.exe` and the install folder; if the boot task was blocked, toggle autostart off and on to recreate it.

**Q The version shown in Settings → Apps is wrong.**
Older installs can leave a stale value; one launch corrects it.

---

## Running

**Q "Run now" does nothing.**
In order: paths correct? MAA has "exit emulator when finished"? what is the first error in the log? See [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup).

**Q Will it launch MAA / MaaEnd twice?**
The 2.0 default (config injection) **will not take over a running MAA**: it reports an error and asks you to quit MAA first (or switch control mode to "Click"). MaaEnd is started from the command line and is not affected.

**Q It says "MAA is already running".**
Quit MAA first (including the tray icon), or switch "Settings → Run control → Control mode" to "Click".

**Q MAA starts but the tasks never begin.**
It fails after 90 s when the readiness marker never shows. Read `<MAA dir>\debug\gui.log`, make sure the active scheme has tasks, and check that no update or announcement popup is covering the window; switch to click mode from Self-check if needed.

**Q The result is "cannot tell".**
The upstream changed its closing wording. Judgement rules update remotely — restart MaaAuto to fetch them; if it still fails, export the logs and report it.

**Q The emulator is not closed after a run.**
One of the hard requirements is missing: MAA "exit emulator when finished", or the final MaaEnd "close program / close emulator" task. 2.0 also closes the Hypergryph launcher at the end of the MaaEnd stage (only `Games.exe`).

**Q The button does nothing and says "Stop task".**
A run is in progress. Pressing it aborts the run (within a second).

**Q How do I fully quit?**
The X **minimises to tray** by default. Use tray → "Exit MaaAuto".

**Q Can I run multiple instances?**
No. One instance ↔ one MAA ↔ one MaaEnd.

**Q Autostart is on but nothing starts at logon.**
The installed build uses scheduled task `MaaAuto` (at logon, highest privileges). Check `schtasks /Query /TN MaaAuto /V /FO LIST` and see whether "Last Run Result" is `0x0`; whitelist it in your security software, or toggle the switch to recreate the task.

---

## Vision and clicking (compatibility mode)

**Q "Link Start!" / "Start Task" is never found.**
Settings → Vision & click → "Test match" and read the score. If below the threshold: lower it to 0.70, widen the scale range, or re-capture the template. Failure screenshots sit next to the log as `find_fail_*.png`.

**Q It hits but clicks slightly off.**
Adjust "click offset" X / Y, or turn "activate before click" off and use PostMessage (many games ignore background clicks).

**Q Clicks have no effect at all.**
The window is covered, minimised, or in an invisible RDP session. Keep "minimise main window during tasks" on and avoid disconnected RDP.

**Q It broke after changing monitor or scaling.**
Multi-scale matching covers most cases; if not, re-capture the template. The UI scale setting affects only MaaAuto's own window.

---

## Push

**Q No notification after a run.**
Press "Test" in settings first. For ServerChan check the SendKey; for a webhook check reachability. A failed push never affects the task.

**Q Can I customise the message?**
The webhook receives `{title, content}` with the full log; ServerChan sends to WeChat. The format is not configurable.

---

## Updates

**Q Will updating lose my settings?**
No. `config/`, `logs/` and `.maaauto.json` are never replaced.

**Q "Installer too old"?**
Install the full package once; the installer is updated along with it.

**Q Update failed and the app will not start.**
Check for a leftover `config/.upgrading` (auto-cleaned after 5 minutes, safe to delete), and read `config/upgrade_failed.flag` plus `logs/upgrading.log`.

**Q Checking for updates is slow.**
The request runs in a background thread and never blocks the UI; the GitHub API is flaky on some networks, retry later.

---

## UI and config

**Q Text is too small / cramped.**
Settings → Appearance → UI scale (100% / 125% / 150%); use "Restart" when a full window rebuild is needed.

**Q Dialog text is unreadable in the dark theme.**
Defect of 1.4.5 and earlier, fixed in 1.4.6.

**Q The config survives uninstall.**
By design (user data is kept). Delete the install folder to clean up; the uninstaller also supports `/PURGEDATA`.

**Q Where is the config file?**
`config/config.json` in the install folder. The app rewrites the whole file, so **do not edit it while running**.
