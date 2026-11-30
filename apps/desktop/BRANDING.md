# Tecpie Desktop branding

This fork packages Windows/macOS Desktop as **Tecpie Workbench**.

## Sources
- App/tray icons: derived from `tecpie-platform-front-turbo` `apps/micro-base/src/assets/svg-icon/logo.svg`
- Product name / installer / shell locale: `Tecpie Workbench`

## Key files
- `scripts/electron-builder-config.mjs` — `productName`, `artifactName`, tray/icon resources
- `resources/icon-windows.png`, `tray-windows.ico`, …
- `src/locale.ts`, `installer/locales/*`

## Build (unsigned local example)
```bash
cd apps/desktop
# set required env such as DSH_DESKTOP_APP_ID=com.tecpie.workbench
# then follow upstream packaging docs with DSH_DESKTOP_UNSIGNED=1 as needed
```

Protocol scheme remains `dsh` for compatibility with existing tooling.
