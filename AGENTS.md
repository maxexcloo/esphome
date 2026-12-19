# ESPHome

- Reuse `packages/base.yaml`, `packages/diagnostics.yaml`, and
  `packages/web-server.yaml` where they apply.
- Put `substitutions` then `packages` first in device files, and `platform`
  first in platform entries.
- Device and entity names derive Home Assistant entity IDs; check Home Assistant
  impact before renaming them, and keep the factory MAC-suffixed `name` on
  Apollo MSR-2 files (`name_friendly` carries the room).
- Every `web_server` must include `packages/web-server.yaml` (auth on, browser
  OTA off), including over upstream packages.
- Strip upstream provisioning and stock update paths (`captive_portal`,
  `improv_ble`, `improv_serial`, `wifi: ap`, `dashboard_import`, and upstream
  `ota`/`update`/`http_request`).
- Verify firmware compiles with the `Check` workflow (runs on pull requests and
  `workflow_dispatch`); `mise run check` handles static checks locally.
