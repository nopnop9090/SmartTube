# SmartTube Master — Projekt-State

**Letzte Session:** 2026-12-21 (Weekly origin-check cron, Update-Lauf auf 33.02)
**Branch:** `feature/nopnop-port-upstream-33.02-clean` (Port-Commit `HEAD` auf Basis `c8d25e635`)
**Fork master:** Port-Commit (auf nopnop9090/SmartTube gepusht)

## Versionen

| Feld | Wert |
|---|---|
| Upstream (origin/master) | 33.02 (versionCode 2492) |
| Lokal/Fork | 33.02-features-1 (versionCode 2493) |
| FORK_VERSION | `v33.02-features-1` |
| Keystore | `/root/smarttubetv-personal.keystore` (alias `smarttubetv-nopass`) |
| Cert SHA-256 | `b5033cf1915cb8943b74659f49e898a352a2464b6ae6351f05b6830ca9e66cac` |
| APK | `~/SmartTube_beta_33.02-features-1_signed.apk` (universal) |
| APK SHA-256 | `2a4f69535389f83b9f596bec7eddfe7545a304cf69ca744c952fbf5f8977a1f1` |
| APK Größe | 40300006 bytes |
| Release | https://github.com/nopnop9090/SmartTube/releases/tag/v33.02-features-1 |
| Release-Asset | `SmartTube_33.02_nopnop_features.apk` |

## Shield (10.66.128.53:5555)

- Installiert: `33.02-features-1` / versionCode 2493, lastUpdateTime 2026-12-21 03:06:03
- PID beim Check: 9638, kein Crash im Logcat
- Backup vor Deploy: `~/SmartTube_shield_backups/SmartTube_shield_pre_master_port_33.02.apk` (= 32.99-APK)
- Repo-Backup: `~/SmartTube_master_BACKUP_20261221_pre_master_port_33.02`

## Fork-Features (Port-Stand 33.02)

AutoLike, AgeCutoff, ChatFilter (bot/exclam), DualAppUpdate (fork+origin, mit publish-date),
Overlay, 18+ Badge, PlayerTweaks-Index-Schema.

**Index-Schema (kritisch):** Fork 61-68 (AutoLike 61-64, Overlay 65-66, ChatFilter 67-68),
Upstream-Toggle ab 69.

## Letzte Aktionen

1. origin/master 33.02 gefetcht (Update nötig: lokal war 32.99-features-1, 9 Commits Drift)
2. Feature-Patch via `git format-patch -1 b7133a34b` (38 Files)
3. Neuer Branch von origin/master (`c8d25e635`), Submodule outer+inner auf origin-Pins
   (MSC `5d8b966ce`, SM `4307bd0c`)
4. `git apply --3way` → 37/38 clean, 1 Konflikt (`smarttubetv/build.gradle`) fork-wins:
   versionCode 2493, versionName `33.02-features-1`; `FORK_VERSION` → `v33.02-features-1`
5. Build: `:common:compileStbetaReleaseJavaWithJavac` + `:smarttubetv:assembleStbetaRelease` SUCCESSFUL
6. Sign + Verify: `b5033cf1…` ✓, DN `CN=nopnop9090`, universal
7. Deploy: `install -r` → Success (versionCode 2493), PID 9638, kein Crash
8. `.hermes/project.md` aus Doku-Commit `4ee966bdd` wiederhergestellt (format-patch-Pitfall)
9. Commit (noreply-Identity), Push an `fork` (force-with-lease `master:4ee966bdd`), Release `v33.02-features-1`

## Offene Punkte

- Alte Fork-Tags bleiben erhalten — nicht löschen.
- Kein Feature-Debug-Logging im Build (Port ist clean).
