# MAA and MaaEnd Setup

MaaAuto never modifies MAA or MaaEnd; it relies on **external signals** to know they are done. These two settings are yours to make.

> [简体中文](MAA与MaaEnd配置) ｜ Back to [Home](Home-EN)

---

## Hard requirement 1: MAA must enable "Exit emulator when finished"

**Where**: MAA → Settings → Startup → enable "Exit emulator when finished".

### Why

MaaAuto waits for the **emulator process to exit**. Without it:

- the run finishes but the emulator stays open, so MaaAuto keeps waiting;
- after the "game exit timeout" (7200 s = 2 h by default) it declares failure;
- the next scheduled run can be skipped or confused because the emulator is still up.

### How to confirm

Run a task once and look for the "waiting for game exit → exited" lines in the home log, or simply check that the emulator closes when the run ends.

> If you must keep the emulator open for other reasons, you either accept a 2-hour wait per run or lower the exit timeout — but then the automation has no clean ending.

---

## Hard requirement 2: the last MaaEnd task is "Close program" / "Close emulator"

**Where**: MaaEnd → task list → drag to the end → add "Close program" or "Close emulator".

### Why

That task has two jobs:

1. internally, it makes MaaEnd wrap up (exit cleanly / close the emulator);
2. externally, **it is the "MaaEnd finished" signal** — MaaAuto starts its wrap-up and push when the MaaEnd process disappears.

### Why the order matters

- In the middle: MaaEnd shuts itself down before earlier tasks finish; logs look "instantly done" while nothing actually happened.
- Missing: MaaAuto waits until the timeout.

### How to confirm

Run MaaEnd alone once and check that it exits **after the final task completes**. That is the correct behaviour.

---

## Hard requirement 3: correct paths

Settings → Paths:

| Item | What to enter |
| --- | --- |
| MAA path | full path to `MAA.exe` (a file, not a folder) |
| MaaEnd path | full path to `MaaEnd.exe` |

With both set, the order is **MAA → MaaEnd**. Leave one empty if you only use one.

---

## Process names

Settings → Process & timeouts:

| Item | Default | Purpose | How to find it |
| --- | --- | --- | --- |
| Emulator process | `MuMuPlayer.exe` | is the emulator running? | Task Manager → Details → emulator main process |
| PC game process | `Endfield.exe` | is the PC game running? | same; ignore if you only play via emulator |

> Use the **executable name** (with `.exe`), not the window title. A wrong value shows up as "waiting for window" forever or "emulator failed to start".

---

## Emulator and single instance

- Common emulators work (MuMu and others) as long as the process name is right and the window is visible;
- **No multi-instance support**: one MaaAuto instance ↔ one MAA ↔ one MaaEnd;
- 2.0 **closes each stage's own process** as it finishes (MAA → MaaEnd → Hypergryph launcher `Games.exe`), so nothing is left running; turn on "Run control → keep upstreams" when debugging (they are minimised instead of closed);
- config injection **does not need the window in the foreground**; bringing windows back only matters in click mode;
- A disconnected RDP session makes windows invisible and breaks matching — do not rely on disconnected RDP for an unattended machine.

---

## After updating MAA / MaaEnd

> This section only affects the compatibility mode (`control: "click"`). The default config-injection mode never looks at the screen, so a redesign, theme or window-size change cannot break a run.

In click mode, upstream updates often **change button rendering**, so templates may no longer match:

1. Settings → Vision & click → "Test match" and read the score;
2. Clearly below the threshold (0.80 default) → press "Capture template", select just the button, save into `config/templates/`;
3. Same-name files in `config/templates/` **override built-ins** and apply immediately — no release needed.

Details: [Settings Reference](Settings-Reference), section "Vision and click (compatibility mode)".
