# Changelog

## v1.3

### What's new
- **New icon.** Shown on the module's action shortcut and in the README.

No changes to how the module works.

### Upgrading
Install this zip from your root manager and reboot. Your `config.sh` is kept.

## v1.2

### What's new
- **Update checks.** Your root manager can now tell you when a new version is out, and show its changelog.
- **License.** Now GPLv3.

No changes to how the module works.

### Upgrading
Install this zip from your root manager and reboot. Your `config.sh` is kept.

## v1.1

### What's new
- **Immich support.** Opening the Immich app connects Tailscale only when you're away from home Wi-Fi (`HOME_SSIDS` in `config.sh`). On home Wi-Fi it leaves Tailscale alone. Frigate still always connects.
- **Home Wi-Fi auto-fill.** At install, `HOME_SSIDS` is set to the Wi-Fi network you're on, so install at home or edit it afterwards. Separate multiple networks with `|`.
- **Config upgrades.** Installing over an existing setup keeps your `config.sh` and adds any new settings to it.
- **Renamed** to Auto-Tailscale (module ID `auto-tailscale`, was `frigate_tailscale`).

### Upgrading from v1.0
Install this zip from your root manager and reboot. The installer copies your old config and the old `frigate_tailscale` module is removed on that reboot.

## v1.0

First release. Connects Tailscale when the Frigate web app opens (cold launch or from Recents), disconnects 15 s after you leave. Auto-detects the Frigate WebAPK at install.
