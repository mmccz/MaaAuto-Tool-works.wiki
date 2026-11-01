# Updates and Versions

> [简体中文](更新与版本) ｜ Back to [Home](Home-EN)

---

## Ways to update

| Way | Entry | Notes |
| --- | --- | --- |
| Manual check | About → "Check for updates" | immediate; shows version diff and release notes |
| Check on start | Settings → General → auto check (on by default) | 5 s after launch, background thread |
| Auto download + update | Settings → General → auto update (off by default) | updates as soon as a new version appears; waits for a running task |
| Manual overwrite | run a new `MaaAuto_Setup_v*.exe` | config and logs are preserved |

During an update the app is asked to exit; the updater replaces files and restarts it, **keeping the original launch mode** (including autostart).

---

## Delta vs full package

1. The updater first looks for `MaaAuto_delta_v{old}_to_{new}.zip` (usually a few hundred KB to a few MB);
2. If the delta does not apply (base files changed, several versions jumped) it silently falls back to the full `MaaAuto_payload_v{new}.zip` (tens of MB);
3. In both cases `config/`, `logs/` and `.maaauto.json` are **never replaced**.

> The 1.4.6 delta is about 30 MB because the bundled dependency versions changed; the upgrade procedure is unchanged and you do not need to download the full package manually.

**Failures roll back automatically** and write the reason to `config/upgrade_failed.flag`, shown on the next start. The upgrade log is `logs/upgrading.log`.

---

## Channels

| Channel | What you see |
| --- | --- |
| `stable` (default) | only official releases (`releases/latest`) |
| `beta` | also pre-releases (`1.0.1b1` / `1.0.1rc1`) |

The channel only controls **which versions are visible**; the upgrade path is identical. To return to stable, wait for a higher stable version or reinstall with the full installer.

---

## Versioning rules

| Change | Which number | Example |
| --- | --- | --- |
| new features, mechanism changes | `X.Y` | 1.4.x → 1.5.0 |
| fixes, copy, polish | `X.Y.Z` | 1.4.5 → 1.4.6 |
| pre-release | suffix | 1.5.0b1, 1.5.0rc1 |

Both repos (app and installer) always share the version, and tags are `vX.Y.Z`.

---

## What is in 1.4.6

- **Unified dialog styling**: every dialog now shares the main window's buttons, radii and text colours — no more black-on-black text or native grey buttons in the dark theme;
- **Table headers no longer turn white** in the dark theme;
- consistent padding and button labels across the time picker, process picker, announcements, tutorial and update dialogs;
- new **Chinese and English user guides** (`docs/guide/zh-CN.md`, `docs/guide/en-US.md`) — this wiki grew out of them.

Full history: [CHANGELOG](https://github.com/mmccz/MaaAuto-Tool-works/blob/main/CHANGELOG.md).

---

## Announcements do not need a release

- The source is `MaaAutoProject/resources/announcements.json` in the repo;
- The app fetches it from `raw.githubusercontent.com` (jsDelivr mirror as fallback) and caches it to `config/announcements_cache.json`;
- A new `id`, or a changed `updated`, marks the entry unread (red dot + one popup);
- Offline, the cached copy is used, then the copy shipped with the installer.

---

## What "installer too old" means

The app requires a minimum installer version. If the installed updater cannot handle a newer upgrade flow, the app says so.

Fix: install the **full package** once; the installer updates too and automatic updates work again.

---

## Manual downgrade

There is no one-click downgrade:

1. download the target version's `MaaAuto_Setup_v*.exe`;
2. install over the current one (config and logs are preserved);
3. temporarily disable "auto check for updates", otherwise it will prompt again right away.
