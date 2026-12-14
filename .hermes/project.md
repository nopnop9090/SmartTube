# SmartTube Master — Projekt-State

**Letzte Session:** 2026-12-14 (Weekly origin-check cron)
**Branch:** `feature/nopnop-port-upstream-32.97-clean` (Commit `7035b1ae6`)
**Fork master:** `7035b1ae6` (auf nopnop9090/SmartTube gepusht)

## Versionen

| Feld | Wert |
|---|---|
| Upstream (origin/master) | 32.97 (versionCode 2487) |
| Lokal/Fork | 32.97-features-1 (versionCode 2488) |
| FORK_VERSION | `v32.97-features-1` |
| Keystore | `/root/smarttubetv-personal.keystore` (alias `smarttubetv-nopass`) |
| Cert SHA-256 | `b5033cf1915cb8943b74659f49e898a352a2464b6ae6351f05b6830ca9e66cac` |
| APK | `~/SmartTube_beta_32.97-features-1_signed.apk` |
| APK SHA-256 | `9a5f8db97eabe2170fb3e45ad42d91220d1c0e40d699db809d7803a6f1655a0d` |
| Release | https://github.com/nopnop9090/SmartTube/releases/tag/v32.97-features-1 |
| Release-Asset | `SmartTube_32.97_nopnop_features.apk` (40287718 bytes) |

## Shield (10.66.128.53:5555)

- Installiert: `32.97-features-1` / versionCode 2488, lastUpdateTime 2026-12-14 03:11:10
- PID beim Check: 31703, kein Crash im Logcat
- Repo-Backup: `~/SmartTube_master_BACKUP_20261214_pre_master_port_32.97`

## Fork-Features (Port-Stand 32.97)

AutoLike, AgeCutoff, ChatFilter (bot/exclam), DualAppUpdate (fork+origin, mit publish-date),
Overlay, 18+ Badge, PlayerTweaks-Index-Schema.

**Index-Schema (kritisch):** Fork 61-68 (AutoLike 61-64, Overlay 65-66, ChatFilter 67-68),
Upstream-Toggle ab 69 (live edge → 69).

## Letzte Aktionen

1. origin/master 32.97 gefetcht (Update nötig: lokal war 32.93-features-1)
2. Feature-Patch via `git format-patch -1 300fb847f` (38 Files)
3. Neuer Branch von origin/master (`53cc10240`), Submodule outer+inner auf origin-Pins
   (MSC `ea0e04ad` — war `3ab555b1`, SM `3ba376dd`)
4. `git apply --3way` → 1 Konflikt (`smarttubetv/build.gradle` versionCode/versionName) aufgelöst:
   versionCode 2488, versionName `32.97-features-1`; `FORK_VERSION` in `common/build.gradle`
   auf `v32.97-features-1` (CRLF erhalten)
5. Build: `:common:compileStbetaReleaseJavaWithJavac` + `:smarttubetv:assembleStbetaRelease` SUCCESSFUL
6. Sign + Verify: `b5033cf1…` ✓, DN `CN=nopnop9090`
7. Deploy: `install -r` → Success (Incremental-Exception cosmetic), PID 31703, kein Crash
8. Commit `7035b1ae6` (noreply-Identity), 38 Files, +1936/−244
9. Push an `fork` — force-with-lease `master:300fb847f` → `7035b1ae6`
10. Release `v32.97-features-1` erstellt, Asset `SmartTube_32.97_nopnop_features.apk`

## Offene Punkte

- `v32.19-features-3` (alter fork/master-Stand) ist als Tag erhalten — nicht löschen.
- Kein Feature-Debug-Logging im Build (Port ist clean).
