# Trollminus TrollStore (fork of opa334/TrollStore)

Branch `trollminus`. Same TrollStore UI and feature set, retargeted for the jailbreak layout so apps land in
`/var/jb/Applications` and stay deletable.

## Build flag: `-DTROLLMINUS`

| Piece | What changes |
|---|---|
| `Shared/TSUtil.h` | `TROLLMINUS_APPS_DIR = /var/jb/Applications`, `TROLLMINUS_MARKER_EXT = .trollminus`, `trollminusInstalledAppPathForAppId()` |
| `Shared/TSUtil.m` | Installed-app enumeration reads `/var/jb/Applications/*.app` + `<app>.trollminus` markers; `trollStoreAppPath()` = `/var/jb/Applications/TrollStore.app`; `spawnRoot()` falls back to `jbctl internal exec_root` when persona-99 spawn fails (iOS 27 EPERM) |
| `RootHelper/main.m` | `installAppTrollminus()`: sign (ldid + fastPathSign CoreTrust bypass) → copy flat to `/var/jb/Applications/<Name>.app` → chown 501:501 + modes → write marker `_TrollStore` → `registerPath(..., system)` (lsd rootless hooks). Uninstall removes bundle + marker + data container, unregisters. No installd, no MCM container |
| `TrollStore/TSSettingsListController.m` | "Trollminus" settings section showing the install folder; disables upstream self-update prompt so GitHub releases cannot overwrite the patched build |
| `TrollStore/Resources/Info.plist` | `TSTrollminus = true` marker key |
| `Makefile` | `make make_trollminus` → builds fastPathSign, roothelper (TROLLMINUS=1), TrollStore.app (TROLLMINUS=1), embeds `ldid` if present, packs `_build/TrollStore.tar` |

## Build

```sh
curl -fL https://github.com/opa334/ldid/releases/latest/download/ldid -o ldid && chmod +x ldid
gmake make_trollminus          # needs theos + iPhoneOS16.5.sdk + libarchive + openssl pkg-config
# -> _build/TrollStore.tar  (uncompressed tar containing TrollStore.app + trollstorehelper + ldid)
```

The Installer IPA's GitHub Actions workflow does this automatically and drops the tar into
`Application/Dopamine/Resources/TrollStore.tar`.

## Install layout

```
/var/jb/Applications/TrollStore.app              TrollStore itself (trustcached, uicache -a)
/var/jb/Applications/TrollStore.app.trollminus   marker: "_TrollStore"
/var/jb/Applications/SomeApp.app                 installed from IPA via TrollStore
/var/jb/Applications/SomeApp.app.trollminus      marker: "_TrollStore"
```

Uninstalling from the TrollStore list deletes the bundle, the marker and the app data container — the app is
a normal rootless app, not a fake system app.
