# Developer Guide

For people changing code, running tests, and cutting releases. **If you only use the app, [Getting Started](Getting-Started) is enough.**

> [简体中文](开发者指南) ｜ Back to [Home](Home-EN)

---

## Repository

There is **one** repo since 2026-11-01 (the installer was merged in):

| Path | Responsibility | Stack |
| --- | --- | --- |
| [MaaAuto-Tool-works](https://github.com/mmccz/MaaAuto-Tool-works) | Main app: UI, scheduler, config injection / compatibility clicking, log judgement, push, update check | Python 3.15 + PySide6 + OpenCV |
| ↳ `MaaAutoInstaller/` | Installer / updater / uninstaller + release tooling | Python + Inno Setup |

**Since 1.0.0 the app is prebuilt in CI**: user machines never run Python, pip or PyInstaller.

---

## Main app layout

```
MaaAutoProject/
├─ main.py              entry point (must run inside MaaAutoProject)
├─ app_info.py          version + frozen contract constants
├─ automation.py        the per-run state machine
├─ vision.py            OpenCV multi-scale template matching
├─ input_driver.py      SendInput / PostMessage clicking
├─ config_manager.py    config/config.json load, defaults, save
├─ schedule_utils.py    times, weekdays, catch-up, de-duplication
├─ notifier.py          ServerChan / webhook / system notification
├─ process_utils.py     enumerate, activate, minimise, close processes
├─ autostart.py         scheduled task / registry autostart
├─ update_checker.py    query releases, compare versions, download
├─ upgrade_guard.py     upgrade handshake (.upgrading / failure flag / relaunch args)
├─ system_info.py       resolution and DPI awareness
├─ apps_registry.py     Settings → Apps registration
├─ diagnose.py          environment diagnostics
├─ build.py             PyInstaller build
├─ deploy_dev.py        deploy a dev build to a local install
├─ ui/                  main window, pages, dialogs, widgets
├─ themes/              dark.qss / light.qss ({accent} placeholders)
├─ i18n/                zh_CN.json / en_US.json
└─ resources/           built-in templates, announcement JSON, icons
```

Installer repo: `MaaAutoInstaller/installer/` (core logic, UI, `contract.py`), `packaging/` (Inno scripts and languages), `tools/` (`build_release.py`, `verify_release.py`, `verify_release_meta.py`, `smoke_install.py`, `repair_integration.py`, `fake_release_server.py`, `upgrade_stub.py`).

---

## Local development

```powershell
git clone https://github.com/mmccz/MaaAuto-Tool-works.git
cd MaaAuto-Tool-works\MaaAutoProject
py -m pip install -r requirements.txt
py main.py
```

- Python 3.11+ required (development and CI use **3.15**);
- use the python.org build, not Microsoft Store Python;
- must start inside `MaaAutoProject` (relative paths).

---

## Key modules added in 2.0

| File | Purpose |
| --- | --- |
| `upstream.py` | Upstream contract (`Issue` / `Outcome` / `Upstream`) so orchestration can be tested with fakes |
| `run_state.py` | Seven-state run log + per-stage resume (`--resume-run`) |
| `log_monitor.py` | Incremental tail, continuation-line merging, rule matching, both judges |
| `injector.py` | Active-scheme injection, byte-exact backup/restore, crash compensation |
| `upstream_maa.py` / `upstream_maaend.py` | The two upstream adapters (readiness, judgement, teardown) |
| `orchestrator.py` | Single source of truth for a run, classified retries, circuit breaker |
| `selfcheck.py` / `ui/setup_wizard.py` | Read-only self-check + four-step first-run wizard |
| `maaend_update.py` | MaaEnd pending-update hand-off |
| `resources/log_rules.json` | Judgement rules (same remote channel as announcements) |

---

## Tests

```powershell
# main app (repo root)
py -m pytest tests -q
# installer (subfolder)
cd MaaAutoInstaller; py -m pytest tests -q
```

- Current size: **362** tests in the app, **99** in the installer (as of 2.0.0);
- Tests are **pure logic**: no screen capture, no real mouse injection, no network (all calls mocked);
- Tests asserting Chinese copy assert the exact Chinese string — changing copy changes tests, deliberately;
- The `tests` workflow runs both suites on push / PR to `main` (markdown-only changes are skipped).

---

## Conventions

| Convention | Rule |
| --- | --- |
| Comments / docstrings | **English always** |
| User-facing strings | Chinese source text + `i18n/*.json` for English; never build language logic in code |
| Styling | put it in `themes/*.qss` with `{accent}` / `{accent_rgb}` placeholders; do not scatter colours in Python |
| Dialogs | primary action uses `PrimaryButton`, secondary uses `GhostButton`, matching the main window |
| Dependencies | remember that changes affect delta size (Qt binaries are >90% of the payload) |

---

## Frozen contract (changing it means releasing app and installer together)

`app_info.py` ↔ installer `installer/contract.py`:

| Constant | Purpose |
| --- | --- |
| `APP_UPDATE_API` | release lookup endpoint |
| `APP_MIN_INSTALLER_VERSION` | minimum installer version the app accepts |
| `APP_PAYLOAD_ASSET_PREFIX` | asset-name prefix for payload / delta |

The two sides only shake hands through three files:

| File | Written by | Read by | Meaning |
| --- | --- | --- | --- |
| `config/.upgrading` | updater | app | exists → exit; leftover cleaned after 5 minutes |
| `config/upgrade_failed.flag` | updater | app | JSON, deleted after showing the dialog |
| `config/last_launch_args.json` | app | updater | restores `--autostart` etc. on relaunch |

> Changing the contract is a protocol change: the app and the installer must ship together, otherwise upgrades break for existing users.

---

## Build and release

```powershell
# 1) build the app (onedir)
cd MaaAutoProject
py build.py

# 2) installer / payload / delta (run at the repo root; the script lives in MaaAutoInstaller/)
py MaaAutoInstaller\build_release.py --source-dir <app dir> --delta-auto
#    skip rebuilding the app if already built; CI passes no --iscc and the script auto-detects Inno Setup

# 3) verify artefacts
py MaaAutoInstaller\tools\verify_release.py <version>
py MaaAutoInstaller\tools\verify_release_meta.py mmccz/MaaAuto-Tool-works <version>
```

Release SOP:

1. change code / docs, run both test suites;
2. bump all three version fields: `app_info.APP_VERSION`, `MaaAutoInstaller/VERSION`, `installer/__init__.__version__`;
3. update `CHANGELOG.md`, `RELEASE_NOTES.md` (it becomes the release body), README badges, and the announcement JSON `updated`;
4. push `main` → tag `vX.Y.Z` and push the tag;
5. the `release` workflow (Python 3.15) builds and **publishes directly**: Setup / Online / payload / delta / `SHA256SUMS.txt`;
6. verify the release assets and `SHA256SUMS.txt`, then archive the release notes.

> Pre-releases use `vX.Y.ZbN` / `vX.Y.ZrcN` and are marked prerelease automatically; only stable versions become `releases/latest`.

---

## Pitfalls

| Pitfall | Detail |
| --- | --- |
| Forgetting a version field | bumping only `APP_VERSION` leaves `MaaAutoInstaller/VERSION` stale and the install manifest records the wrong version (CI smoke catches it) |
| Unpinned dependencies | ranges like `PySide6>=6.5.0` pull a different wheel on rebuild; the delta package grows from hundreds of KB to tens of MB |
| Hand-editing `config.json` | the app rewrites the whole file; running-edits get overwritten |
| Debugging inside a live install | use `deploy_dev.py` or a separate folder; never touch a working installation |
| Chinese comments | against project convention; review will ask for a change |
