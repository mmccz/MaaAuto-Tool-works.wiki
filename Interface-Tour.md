# Interface Tour

Three pages, one sidebar (swipe left/right also switches).

> [简体中文](界面导览) ｜ Back to [Home](Home-EN)

---

## Home

| Area | Content |
| --- | --- |
| Status | idle / running / stopped, last run, next run, total runs |
| Actions | **▶ Run now**; while running it becomes **■ Stop task** |
| Log panel | Current run, coloured by level, 2000 lines max, auto-scroll; "Clear" clears **the view only** |
| Entries | Announcements (red dot when new), tutorial |
| Tray | Whether closing the window keeps it in the tray depends on settings |

**Button state machine**: idle → "Run now" becomes "Stop task" → back to idle when the run ends. If the button shows "Stop task" and does nothing else, a run is in progress.

---

## Settings

Eight groups, with jump tabs at the top:

| Group | Contents |
| --- | --- |
| Paths | MAA, MaaEnd, ServerChan SendKey, webhook |
| Run control (2.0) | control mode (inject / click), MaaEnd instance, stage retries, update timing, keep upstreams, launcher process |
| Process & timeouts | emulator / PC game process names, wait-for-window, game start, game exit timeouts, retries |
| Vision & click (compatibility) | only shown when control mode is "Click": search scope, threshold, scale range, click mode, click verify, template dir, capture template, test match |
| Foreground | do nothing / close all foreground apps / close blacklist only |
| Schedule & push | enable schedule, times, weekdays, autostart |
| Appearance | theme, accent, background image, UI scale, animation, language |
| General | system notification, close to tray, kill related processes on exit, auto check, auto download, channel, log retention |

**There is no Save button** — every change is written immediately and takes effect at once. Item-by-item details: [Settings Reference](Settings-Reference).

> The default config-injection mode never looks at the screen, so the whole vision group is collapsed; switch control mode to "Click" to see it.

---

## About

- Version and dependency versions;
- "Check for updates" (also available automatically in Settings);
- "Open config folder", "Open log folder", "Export logs";
- Project links and license.

---

## Tray and closing behaviour

| Action | Result |
| --- | --- |
| Click the X | By default **minimises to tray** and keeps running (Settings → General → Close to tray) |
| Right-click tray icon | Show, Settings, Stop, Restart, Exit |
| Really quit | Tray → "Exit MaaAuto"; with "kill related processes on exit" it also stops MAA / the emulator |

> While a task is running, Exit is blocked or asks you to stop first, so no half-finished emulator is left behind.

---

## Dialogs

- **Tutorial**: shown on first start, reopenable from Home; the two mandatory MAA / MaaEnd settings are highlighted in warning blocks.
- **Announcements**: updates and usage notes (bilingual), fetched from GitHub — **changing announcements does not require a release**.
- **Update dialog**: version comparison, Markdown release notes, buttons "Update now / Later / View release page".
- **System notification**: tray balloon on completion (no log content, can be disabled).

Since 1.4.6 every dialog shares the main window's styling (buttons, radii, text colour); no more black-on-black text in the dark theme. See [Updates and Versions](Updates-and-Versions).

---

## Display issues

| Symptom | Fix |
| --- | --- |
| Text too small / cramped | Settings → Appearance → UI scale (100% / 125% / 150%); use the "Restart" button next to it when a full rebuild is needed |
| Window off screen | Since 1.4.5 the window shrinks to the available area; otherwise remove `window_geometry` from `config/config.json` and restart |
| Unreadable dialog text in dark theme | Defect of 1.4.5 and earlier — update to 1.4.6+ |
| Animation stutters | Settings → Appearance → turn page animation off |
