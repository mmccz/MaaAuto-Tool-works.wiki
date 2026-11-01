# Getting Started

Roughly 15 minutes from zero to your first successful run. **No Python needed** when you use the installer.

> [简体中文](快速开始) ｜ Back to [Home](Home-EN)

---

## 0. You need three things

| Need | Notes |
| --- | --- |
| Windows 10 / 11 (x64) | Windows only |
| MAA and/or MaaEnd | Official builds; this project does not modify them |
| An Android emulator | e.g. MuMu, able to run the game normally |

---

## 1. Install

### Option A: installer (recommended, no Python, no network needed)

1. Open [Releases](https://github.com/mmccz/MaaAuto-Tool-works/releases/latest);
2. Download `MaaAuto_Setup_v<version>-Windows-x64.exe` (~60 MB);
3. Run it: language → install dir → optional tasks (Start menu / desktop icon) → install;
4. Tick "Run MaaAuto" at the end if you like.

Default target is `%LOCALAPPDATA%\Programs\MaaAuto` (**per-user, no UAC during install**). "Install for all users" puts it under `Program Files` and does require elevation.

> `MaaAuto_Online_v<version>.exe` is a ~2 MB bootstrapper that downloads the full package during setup — handy on a good connection.

### Option B: from source (developers)

```powershell
git clone https://github.com/mmccz/MaaAuto-Tool-works.git
cd MaaAuto-Tool-works\MaaAutoProject
py -m pip install -r requirements.txt
py main.py
```

Python 3.11+ (development and CI use 3.15). Use the python.org build, **not** the Microsoft Store one (Store Python redirects `%APPDATA%`, so templates and logs end up somewhere invisible). You must start it inside `MaaAutoProject` — relative paths depend on it.

### Post-install check

- A `MaaAuto` shortcut exists on the desktop / Start menu;
- It appears under Settings → Apps with a version (older installs may show a stale value; one launch fixes it);
- The tutorial pops up on first start.

---

## 2. First-time configuration

> Steps 1 and 2 are mandatory; without them the automation cannot finish a run. Why: [MAA and MaaEnd Setup](MAA-and-MaaEnd-Setup).

- [ ] **MAA**: Settings → Startup → enable "Exit emulator when finished"
- [ ] **MaaEnd**: task list → append "Close program" or "Close emulator" as the **last** item
- [ ] **MaaAuto → Settings → Paths**: `MAA.exe` and `MaaEnd.exe` (leave one empty if unused)
- [ ] **Settings → Process & timeouts**: emulator process name (default `MuMuPlayer.exe`), PC game process (default `Endfield.exe`)
- [ ] **Settings → Run control**: keep control mode at "Config injection"; pick the right MaaEnd instance when MaaEnd has several
- [ ] **Settings → Vision & click** (compatibility mode): only used when control mode is "Click"
- [ ] **Settings → Schedule & push** (optional): times, ServerChan SendKey or webhook
- [ ] **Settings → Appearance** (optional): theme, accent, language, UI scale

Not sure what a setting does? See [Settings Reference](Settings-Reference).

---

## 3. First run

1. Start the emulator once by hand and confirm the game loads;
2. Go back to MaaAuto's home page and press **▶ Run now**;
3. Watch the log: MAA's config written and MAA launched → "connecting to emulator / LinkStartWithTasks" → tasks completing one by one → MAA closed and its config restored → MaaEnd launched → teardown → result pushed.

**Success looks like this:**

- the log ends with a success conclusion;
- run count increases and "last run" updates;
- if push is configured, you receive a message;
- the emulator exits according to MAA's setting.

**Note**: every launch shows one UAC prompt. The app needs elevation to interact with elevated windows — this is expected, not a broken install.

---

## 4. After the first success

| Next | Page |
| --- | --- |
| run automatically every day | [Tasks and Scheduling](Tasks-and-Scheduling) |
| start with Windows | same page, "Autostart" section |
| image matching fails (click mode only) | [Troubleshooting](Troubleshooting) |
| new machine / new resolution | [Settings Reference](Settings-Reference) + [Troubleshooting](Troubleshooting) |
| migrate or uninstall | [FAQ](FAQ) |

---

## If something goes wrong

1. Find the first red / error line in the home log;
2. Open `logs\<year>\<month>\<day>\run_<N>_<HHMMSS>\task.log`; failures leave a screenshot `find_fail_*.png` next to it;
3. Use "About → Export logs" to keep a bundle;
4. Still stuck — open an [issue](https://github.com/mmccz/MaaAuto-Tool-works/issues) with that bundle attached.
