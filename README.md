# HA Dock – Firmware & Web Installer

**Install:** https://murtzl.github.io/ha-dock-firmware/ (Chrome or Edge, USB-C data cable)

This repo is generated automatically. It holds the ESPHome firmware of the
HA Dock v2.1 (ESP32-S3, 2.42" or 0.96" OLED), the ready-built images and the
web installer page. PCB and case files are not part of this repo.

| File | Purpose |
|---|---|
| `ha-dock-242.yaml`, `ha-dock-096.yaml` | Firmware for the web installer, one per display |
| `common/` | Shared firmware parts (pages, input, voice, hardware) |
| `homeassistant/` | Blueprint for the touch buttons (import below) and the HA package |
| `firmware/<variant>/` | `manifest.json`, factory image (USB) and OTA image (updates) |

## After flashing

1. Enter your Wi-Fi on the installer page (Improv) or via the hotspot "HA Dock Setup".
2. Home Assistant discovers the dock. Add it, Home Assistant sets the API key.
3. To customise entities, touch thresholds etc.: **Adopt** the device in the
   ESPHome Builder. It creates a short YAML that pulls this repo:

```yaml
packages:
  ha_dock: github://Murtzl/ha-dock-firmware/ha-dock-242.yaml@main
```

   Override any `substitutions:` from `common/` in that file, e.g.
   `light_entity: light.living_room`.

## Blueprint for the buttons

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMurtzl%2Fha-dock-firmware%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fautomation%2Fha_dock_buttons.yaml)

Firmware licence: MIT (see `LICENSE`).
