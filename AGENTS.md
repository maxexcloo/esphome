# ESPHome Repository Conventions

## Device YAML Structure

- Keep device-specific YAML small; reuse the shared `base`, `diagnostics` and
  `web-server` packages from `packages/` where they apply.
- Put `substitutions` first and `packages` second.
- Put `platform` first in platform entries.
- Separate top-level blocks with one blank line.
- Do not add blank lines between entries in the same list.

## Configuration

- Follow the naming pattern:
  - filename and `name`: lowercase kebab-case
  - `name_friendly`: title case
- Apollo MSR-2 files keep the factory MAC-suffixed `name` so hostnames and Home
  Assistant devices stay stable; `name_friendly` carries the room.
- Keep custom ESPHome components in `components/`. Load shared C++ helpers as
  headers through `esphome: includes:`, as `biltong-box.yaml` does with
  `components/mini_scale.h`.
- Document non-obvious hardware requirements, such as pin conflicts, bus
  addresses, or DIP-switch settings, next to the relevant component.

## Security

- Every `web_server` requires authentication; include the shared `web-server`
  package, which sets it and disables browser OTA, including on top of
  upstream packages.
- Remove upstream `dashboard_import` when it advertises stock firmware.
- Remove upstream `captive_portal`, `esp32_improv` and fallback `wifi: ap`;
  captive portal OTA ignores `web_server` authentication.

## Validation

- Never compile firmware locally. Verify with the Check workflow, which compiles
  every device on pull requests and dispatches from a branch.
- Check Home Assistant impact before renaming devices or entities; names derive
  their entity IDs.
- If Home Assistant OTA updates fail with "Device rejected the handshake",
  the add-on's own `secrets.yaml` has likely drifted.
- Treat expected board pin warnings separately from configuration or compile
  failures.
