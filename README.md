# ESPHome

Configurations for the ESPHome devices in my homelab.

## Development

Install the [shared Mise configuration](https://github.com/maxexcloo/dotfiles#shared-tools--tasks)
before running local Mise tasks.

Install the pinned tools and run all checks with Mise:

```shell
mise install
mise run check
```

Format files and Python components with `mise run fmt`. CI validates
and compiles affected devices with test secrets. The Home Assistant ESPHome add-on
builds and installs firmware with its own `secrets.yaml` (OTA "Device rejected
the handshake" errors usually mean it has drifted).

## Licence

AGPL-3.0 - see [LICENSE](LICENSE).
