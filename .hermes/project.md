# SmartTube Master — Projekt-State

**Letzte Session:** 2026-12-17 (manueller Update-Lauf auf 32.99)
**Branch:** `feature/nopnop-port-upstream-32.99-clean` (Port-Commit `b7133a34b`)
**Fork master:** `b7133a34b` (auf nopnop9090/SmartTube gepusht)

## Versionen

| Feld | Wert |
|---|---|
| Upstream (origin/master) | 32.99 (versionCode 2489) |
| Lokal/Fork | 32.99-features-1 (versionCode 2490) |
| FORK_VERSION | `v32.99-features-1` |
| Keystore | `/root/smarttubetv-personal.keystore` (alias `smarttubetv-nopass`) |
| Cert SHA-256 | `b5033cf1915cb8943b74659f49e898a352a2464b6ae6351f05b6830ca9e66cac` |
| APK | `~/SmartTube_beta_32.99-features-1_signed.apk` (universal) |
| APK SHA-256 | `d37d35feef9b5deed9688ff3ddb782f7ee85e90214f4cfae8c0be06119c1a073` |
| Release | https://github.com/nopnop9090/SmartTube/releases/tag/v32.99-features-1 |
| Release-Asset | `SmartTube_32.99_nopnop_features.apk` (40283622 bytes) |

## Shield (10.66.128.53:5555)

- Installiert: `32.99-features-1` / versionCode 2490, lastUpdateTime 2026-12-17 23:59:01
- PID beim Check: 13139, kein Crash im Logcat
- Backup vor Deploy: `~/SmartTube_shield_backups/SmartTube_shield_pre_master_port_32.99.apk`
- Repo-Backup: `~/SmartTube_master_BACKUP_20261217_pre_master_port_32.99`

## Fork-Features (Port-Stand 32.99)

AutoLike, AgeCutoff, ChatFilter (bot/exclam), DualAppUpdate (fork+origin, mit publish-date),
Overlay, 18+ Badge, PlayerTweaks-Index-Schema.

**Index-Schema (kritisch):** Fork 61-68 (AutoLike 61-64, Overlay 65-66, ChatFilter 67-68),
Upstream-Toggle ab 69 (live edge → 69).

## Letzte Aktionen

1. origin/master 32.99 gefetcht (Update nötig: lokal war 32.97-features-1, 6 Commits Drift)
2. Feature-Patch via `git format-patch -1 7035b1ae6` (38 Files), Pre-flight `comm -23` leer
3. Neuer Branch von origin/master (`c056940aa`), Submodule outer+inner auf origin-Pins
   (MSC `7fb6662b`, SM `3ba376dd`)
4. `git apply --3way` → 37/38 clean, 1 Konflikt (`smarttubetv/build.gradle`) fork-wins:
   versionCode 2490, versionName `32.99-features-1`; `FORK_VERSION` → `v32.99-features-1`
5. Build: `:common:compileStbetaReleaseJavaWithJavac` + `:smarttubetv:assembleStbetaRelease` SUCCESSFUL
6. Sign + Verify: `b5033cf1…` ✓, DN `CN=nopnop9090`, universal, `v32.99-features-1` im DEX
7. Deploy: `install -r` → Success, PID 13139, kein Crash
8. Commit `b7133a34b` (noreply-Identity), 38 Files, +1936/−244
9. Push an `fork` — force-with-lease `master:8d8b5c0b5` → `b7133a34b`
10. Release `v32.99-features-1` erstellt, Asset `SmartTube_32.99_nopnop_features.apk`

## Pitfall (17.12.2026): `format-patch` setzt `.hermes/project.md` auf alten Stand zurück

Der Port-Patch enthält `.hermes/project.md` (Stand des Vor-Port-Commits). Nach dem
`git apply` ist die Projekt-Doku also wieder auf dem Stand VOR dem letzten Doku-Commit
(hier: 32.72!). Vor dem Doku-Update den aktuellen Stand wiederherstellen:

```bash
git checkout <letzter-doku-commit> -- .hermes/project.md
git add .hermes/project.md
```

## Offene Punkte

- `v32.19-features-3` (alter fork/master-Stand) ist als Tag erhalten — nicht löschen.
- Kein Feature-Debug-Logging im Build (Port ist clean).
