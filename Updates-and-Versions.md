# Updates and Versions

> [简体中文](更新与版本) ｜ Back to [Home](Home-EN)

---

## How updates work

| Way | Entry point | Notes |
| --- | --- | --- |
| Manual check | About → "Check for updates" | Instant, shows the version comparison and release notes |
| Automatic check | Settings → General → auto check (on by default) | Background check 5 s after start, never blocks the UI |
| Auto download and install | Settings → General → auto download (off by default) | Installs by itself; **since 2.0 only between two runs**, and a failure pauses retries for 24 hours |
| Manual overwrite | Download the new `MaaAuto_Setup_v*.exe` and install | Config and logs are preserved |

The app is asked to exit, the updater replaces the files and relaunches it, **keeping the original launch mode** (including autostart).
If the update happened between two runs, the restarted app resumes the round that did not finish (`--resume-run`).

---

## Delta vs full package

1. The updater first looks for `MaaAuto_delta_v{old}_to_{new}.zip` (usually a few hundred KB to a few MB);
2. If the delta does not apply (base files changed, several versions jumped) it silently falls back to the full `MaaAuto_payload_v{new}.zip` (tens of MB);
3. In both cases `config/`, `logs/` and `.maaauto.json` are **never replaced**.

> **The 2.0.0 delta is only 668 KB** (1.4.6 → 2.0.0). The 29.8 MB delta of 1.4.6 came from unpinned dependencies rebuilding the Qt DLLs;
> since 2.0 both `requirements.txt` files pin exact versions, so deltas should stay in that range.

**Failures roll back automatically** and write the reason to `config/upgrade_failed.flag`, shown on the next start. The upgrade log is `logs/upgrading.log`.

**1.4.1 and older**: their releases were removed on 2026-11-01, so those versions get the full package.

---

## Channels

| Channel | What it sees |
| --- | --- |
| `stable` (default) | Only official releases (`releases/latest`) |
| `beta` | Also pre-releases (`1.0.1b1` / `1.0.1rc1`) |

Channels only change *which* versions are visible; the upgrade mechanism is identical. To go back to stable, wait for a higher stable version or reinstall the full package.

---

## Versioning rules

| Change | Which number | Example |
| --- | --- | --- |
| new features, mechanism changes | `X.Y` | 1.4.x → 2.0.0 |
| fixes, copy, polish | `X.Y.Z` | 2.0.0 → 2.0.1 |
| pre-release | suffix | 2.0.1b1, 2.0.1rc1 |

The app and the installer (`MaaAutoInstaller/`) always share the version; tags are `vX.Y.Z`. Since 2.0.0 the `X` segment is `2`.

---

## What is in 2.0.0

**A new way of driving the tools: config injection + log judgement instead of screenshot-and-click.**

- **MAA is driven by config injection** — "Startup → Run directly" is written into the active scheme before launch; the written keys are restored byte for byte afterwards and a kill/power loss is compensated on the next start;
- **MaaEnd runs from the command line** — `--autostart --instance <name> --quit-after-run`;
- **Results come from logs** — `debug/gui.log` and MaaEnd's stdout distinguish all done / partially failed / emulator unreachable / no tasks selected / timeout / stopped; "cannot tell" is never reported as success;
- **Run control group** — control mode, MaaEnd instance, stage retries, update timing, keep-upstreams, launcher process;
- **Four-step first-run wizard + read-only self-check** — paths, config folder, task queue, MaaEnd's closing task, upstream schedule conflicts;
- **Reversible injection + update takeover** — MAA's startup update check / auto download / update prompt / announcement popup are switched off during a run and restored afterwards; a registered pending update package is detached and re-registered after the round;
- **Per-stage teardown** — MAA → MaaEnd → Hypergryph launcher `Games.exe` (`taskkill /F /T` tree kill); `keep_upstream` keeps them;
- **Pinned dependencies** — both `requirements.txt` files pin exact versions so deltas stop ballooning;
- the 1.x vision/click path is kept as the compatibility mode (`control: "click"`).

Full history: [CHANGELOG](https://github.com/mmccz/MaaAuto-Tool-works/blob/main/CHANGELOG.md).

---

## Announcements need no release

The home-page announcements are not compiled into the app:

- the source is `MaaAutoProject/resources/announcements.json` in the repo;
- at start the app fetches it from `raw.githubusercontent.com` (falling back to a jsDelivr mirror) and caches it in `config/announcements_cache.json`;
- a new `id` — or a changed `updated` — shows the red dot and pops the dialog once;
- offline it uses the cache, then the copy bundled with the installer.

**The judgement rules (`resources/log_rules.json`) use the same dual-source channel**: when an upstream changes its closing wording, edit that file and push to `main` — no release needed.

---

## What does "installer too old" mean?

There is a minimum installer version. After the app updates, an older installer may not understand the new upgrade flow and shows "installer too old".

Fix: install the **full package** once — the installer updates too, and in-app upgrades work again.

---

## Manual downgrade

There is no one-click downgrade. To roll back:

1. download the target `MaaAuto_Setup_v*.exe`;
2. install over the current version (config and logs are kept);
3. turn "Settings → General → auto check for updates" off for a while, or it will offer the upgrade again.
