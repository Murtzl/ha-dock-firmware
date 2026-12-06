# HA Dock – DIY voice & touch panel for Home Assistant

![HA Dock](img/hero.webp)

A battery-powered desk panel for Home Assistant: say the wake word, set a
pasta timer, read "Washing machine done" on the OLED until you tap it.
ESPHome, fully local, custom PCB, 3D-printed case.

**Install the firmware from your browser:** https://murtzl.github.io/ha-dock-firmware/
(Chrome or Edge, USB-C data cable)

**Build kit** (PCB files, case, build guide): coming soon on Cults3D.

> **Status:** the design is finished and the firmware builds automatically,
> but no prototype has been built yet. The first builds are also the first
> real-world test. Images are renders.

## What it does

- **Local wake word:** "Okay Nabu", "Hey Jarvis" or "Hey Mycroft", detected on the
  dock and switchable in Home Assistant without reflashing. Speech goes to your
  Assist pipeline (Home Assistant Cloud or fully local).
- **Voice timers** *(new in 2.2)*: remaining time big on the display, rings and
  blinks when done, tap any field to stop.
- **Messages on the display** *(new in 2.2)*: send a title and up to three lines from
  any automation, with optional chime and LED pulse. Stays until someone taps;
  Home Assistant gets an "acknowledged" event back.
- **Three touch fields** with short and long press, plus a **hardware mic mute**
  (separate touch chip cuts power to the microphone).
- **At a glance:** clock, heating, power usage, weather preview, room climate from
  the built-in SHT40.
- **Stereo speakers, 2000 mAh battery, USB-C charging, four RGB status LEDs.**
- **Dashboard & blueprints** *(new in 2.2)*: ready-made dashboard, blueprints for
  buttons, "notify on the display" and a "message to the dock" script.
- **Two display sizes:** 2.42" (SSD1309) or 0.96" (SSD1306) OLED, same board and body.

| | |
|---|---|
| ![Dashboard](img/dashboard.webp) | ![Two displays](img/two-displays.webp) |
| ![Inside](img/inside.webp) | ![PCB](img/board.webp) |

## What's in this repo

This repo is generated automatically from the project's main repo. PCB and
case files are not part of it.

| File | Purpose |
|---|---|
| `ha-dock-242.yaml`, `ha-dock-096.yaml` | Firmware for the web installer, one per display |
| `common/` | Shared firmware parts (pages, input, voice, notifications, hardware) |
| `homeassistant/` | Dashboard, blueprints and the HA package |
| `firmware/<variant>/` | `manifest.json`, factory image (USB) and OTA image (updates) |
| `index.html`, `img/` | Project page and web installer |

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

## Blueprints

| | |
|---|---|
| [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMurtzl%2Fha-dock-firmware%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fautomation%2Fha_dock_buttons.yaml) | Touch buttons (short and long press) |
| [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMurtzl%2Fha-dock-firmware%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fautomation%2Fha_dock_notify.yaml) | Notify on the display |
| [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMurtzl%2Fha-dock-firmware%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fscript%2Fha_dock_message.yaml) | Script "Message to the dock" |

Setup of voice, timers and messages: `homeassistant/SMART_HOME_EN.md` (German: `SMART_HOME.md`).

Firmware licence: MIT (see `LICENSE`). Unofficial community project, not
affiliated with Home Assistant, ESPHome or Nabu Casa.
