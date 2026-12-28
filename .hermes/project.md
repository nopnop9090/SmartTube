# SmartTube Master — Projekt-State

**Letzte Session:** 2026-12-28 (Weekly origin-check cron, Update-Lauf auf 33.05)
**Branch:** `feature/nopnop-port-upstream-33.05-clean` (Port-Commit `c5148913a` auf Basis `1c7b82714`)
**Fork master:** Port-Commit (auf nopnop9090/SmartTube gepusht)

## Versionen

| Feld | Wert |
|---|---|
| Upstream (origin/master) | 33.05 (versionCode 2495) |
| Lokal/Fork | 33.05-features-1 (versionCode 2496) |
| FORK_VERSION | `v33.05-features-1` |
| Keystore | `/root/smarttubetv-personal.keystore` (alias `smarttubetv-nopass`) |
| Cert SHA-256 | `b5033cf1915cb8943b74659f49e898a352a2464b6ae6351f05b6830ca9e66cac` |
| APK | `~/SmartTube_beta_33.05-features-1_signed.apk` (universal) |
| APK SHA-256 | `45090c04a641a9fb07d86c2527278ebb013e7dee6a7a53492046a495519ff311` |
| APK Größe | 40324640 bytes |
| Release | https://github.com/nopnop9090/SmartTube/releases/tag/v33.05-features-1 |
| Release-Asset | `SmartTube_33.05_nopnop_features.apk` |

## Shield (10.66.128.53:5555)

- ⚠️ Bei Build-Zeitpunkt (2026-12-28 03:00 CET) NICHT erreichbar: `No route to host`,
  ping 100% loss, ARP `incomplete` → Shield war aus/offline.
- Deploy daher OFFEN: `adb -s 10.66.128.53:5555 install -r ~/SmartTube_beta_33.05-features-1_signed.apk`
  (vorher `adb connect 10.66.128.53:5555` + versionCode-Check)
- Kein Shield-Backup dieser Runde (Gerät offline) — letzter Backup:
  `~/SmartTube_shield_backups/SmartTube_shield_pre_master_port_33.02.apk`
- Repo-Backup: `~/SmartTube_master_BACKUP_20261228_pre_master_port_33.05`

## Fork-Features (Port-Stand 33.05)

AutoLike, AgeCutoff, ChatFilter (bot/exclam), DualAppUpdate (fork+origin, mit publish-date),
Overlay, 18+ Badge, PlayerTweaks-Index-Schema.

**Index-Schema (kritisch):** Fork 61-68 (AutoLike 61-64, Overlay 65-66, ChatFilter 67-68),
Upstream-Toggle ab 69.

## Letzte Aktionen (2026-12-28)

1. origin/master 33.05 gefetcht (Update nötig: lokal war 33.02-features-1, 26 Commits Drift)
2. Feature-Patch via `git format-patch -1 57d4c899a` (37 Files)
3. Neuer Branch von origin/master (`1c7b82714`), Submodule outer+inner auf origin-Pins
   (MSC `ad6faff44`, SM `79fa0f33`)
4. `git apply --3way` → 35/37 clean, 2 Konflikte:
   - `smarttubetv/build.gradle` → fork-wins: versionCode 2496, versionName `33.05-features-1`
   - `MediaServiceManager.java` → Konflikt war reines CRLF-Artefakt (Fork-Patch LF-normalisiert);
     Lösung: `git checkout --ours` (origin 33.05) + semantische Fork-Änderungen per Python
     re-appliziert (AgeCutoff-Extra-Continuations, clearBrowseContinuationCaches,
     TextUtils/AgeCutoffData-Imports). Anker-Falle: `RxHelper.disposeActions(mMetadataAction…`
     matchte auch eine Zeile in loadMetadata → Compile-Fehler; korrekter Anker ist
     `public void disposeActions() {`
5. `FORK_VERSION` in common/build.gradle → `v33.05-features-1` (escaped; BuildConfig geprüft)
6. Build: `:common:compileStbetaReleaseJavaWithJavac` + `:smarttubetv:assembleStbetaRelease` SUCCESSFUL
7. Sign + Verify: `b5033cf1…` ✓, DN `CN=nopnop9090`, versionCode 2496, versionName 33.05-features-1
8. `.hermes/project.md` aus Repo-Backup wiederhergestellt (format-patch erfasst sie nicht)
9. Commit (noreply-Identity), Push an `fork` (force-with-lease `master:718eca3ca`), Release `v33.05-features-1`
10. Deploy auf Shield: ÜBERSPRUNGEN — Gerät nicht erreichbar

## Offene Punkte

- Shield-Deploy von 33.05-features-1 nachholen sobald Shield wieder online ist.
- Alte Fork-Tags bleiben erhalten — nicht löschen.
- Kein Feature-Debug-Logging im Build (Port ist clean).
