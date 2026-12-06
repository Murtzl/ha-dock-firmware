# Smart home extras: voice assistant, timers, messages, dashboard

From firmware **2.2**. Everything here is optional, the dock works without it. The files are in `03_Firmware/homeassistant/`:

| File | Purpose |
|---|---|
| `dashboard/ha_dock_dashboard_en.yaml` | Ready-made dashboard (status, battery, room climate, Assist, messages, settings) |
| `dashboard/ha_dock_card_en.yaml` | One compact card for an existing dashboard |
| `blueprints/script/ha_dock_message.yaml` | Script "message on the dock", callable from any automation |
| `blueprints/automation/ha_dock_notify.yaml` | "When X happens, show it on the dock" without any YAML |
| `blueprints/automation/ha_dock_buttons.yaml` | Assign the three buttons freely (short/long) |
| `ha_dock_package.yaml` | Helpers for the weather preview and the update counter (info page) |

The firmware names its entities in German, so the entity IDs contain German words (*Nachricht* = message, *Taste* = button, *Akku* = battery). The examples use the prefix `ha_dock_`. Yours contains your dock's name, e.g. `text.ha_dock_1a2b3c_nachricht` (web installer) or `text.ha_dock_v2_1_nachricht` (self-built). You find it under *Settings → Devices & services → ESPHome → HA Dock*.

## 1. Set up the voice assistant

The dock detects the wake word itself (microWakeWord). Only after that does audio go to Home Assistant, which handles speech recognition, the answer and speech output (the "Assist pipeline").

**Step 1: pipeline in Home Assistant** (*Settings → Voice assistants*). Three options:

| Option | Speech-to-text / text-to-speech | Good for |
|---|---|---|
| **Home Assistant Cloud** | Nabu Casa (subscription) | Easiest, understands free sentences very well, fast even on a Raspberry Pi |
| **Local: Speech-to-Phrase + Piper** | Apps (formerly add-ons) "Speech-to-Phrase" and "Piper" | Fully offline and fast, but only understands commands for your devices (lights on, timers …), no free questions |
| **Local: Whisper + Piper** | Apps "Whisper" and "Piper" | Offline with free sentences. Slow on a Raspberry Pi 4 (several seconds), fine on a mini PC (e.g. Intel N100) |

Pick your language. With a language model (e.g. OpenAI, Google, Ollama) as *conversation agent* you can also ask general questions. Leave *Prefer handling commands locally* on, so device commands still run locally and fast.

**Step 2: assign the dock** (*Settings → Devices & services → ESPHome → HA Dock*, section *Configuration*):

- **Assistant:** the pipeline from step 1 (or *Preferred*).
- **Wake word:** *Okay Nabu* (default), *Hey Jarvis* or *Hey Mycroft*. All three are on the dock, switching needs no re-flash.
- **Finished speaking detection:** *Default*. If it cuts you off too early: *Relaxed*.

**Step 3: expose devices.** Assist only controls what is exposed under *Settings → Voice assistants → Expose*. Give areas and names the way you say them ("living room light").

**Test:** say "Okay Nabu", wait until the LEDs pulse blue, then "What time is it?".

| LEDs | Meaning |
|---|---|
| blue, pulsing | listening |
| purple, running light | thinking |
| cyan | answering |
| red, steady | microphone muted (top touch pad) |
| red, blinking | error (e.g. pipeline not reachable) |
| white, blinking | timer finished |
| yellow, pulsing | message waiting |
| orange, slow | charging |

**Mute:** the top touch pad cuts the microphone's power in hardware. The red LED and the microphone icon on the display show it; then the dock cannot hear anything.

**Volume:** entity *Lautsprecher* (media player) on the dashboard, or by voice: "Set the volume to 30 percent".

**Not working?**

- Never reacts to the wake word: set `mic_channel: right` instead of `left` in the YAML (microphone tolerance), flash again.
- Triggers by itself too often: try another wake word or raise `wake_word_probability` (e.g. `"0.99"`).
- Misunderstands you: *Settings → Voice assistants → pipeline → ⋮ → Debug* shows what was recognized.

## 2. Timers by voice

"Okay Nabu, set a timer for 10 minutes", "pasta timer 8 minutes", "how much time is left?", "cancel the timer".

- The remaining time is shown large on the start page (instead of the clock, which moves small to the right); with several timers the shortest one with "2 TIMER". In idle mode the big clock shows the remaining time.
- When it has finished: overlay "Timer" with its name, white blinking LEDs, the dock beeps every 2.5 s. **Tap any button** to stop the alarm. It stops by itself after 3 min at the latest (`timer_ring_max_s`), the overlay stays until tapped.
- Timers run on the dock. A restart clears them.

## 3. Messages on the display

Examples: washing machine done, mail is here, door left open, take out the trash, medication reminder.

The message fills the display: title in the black bar (about 18 characters), below it up to 3 lines of text (about 60 characters, wrapped automatically, `\n` forces a new line). It keeps the display awake and stays **until someone taps a button**, or until the set seconds have passed. The tap only dismisses it, no button action runs. Optional gong and yellow pulsing LEDs.

### a) Without YAML: blueprint "Notify on the display"

*Settings → Automations & scenes → Blueprints → Import blueprint* (or copy the file to `/config/blueprints/automation/ha_dock/`). Then *Create automation*: pick an entity (e.g. washing machine), a state (e.g. `off`), a duration, title, text, gong. With *Hide again when the state ends* the message disappears by itself (door closed again).

Import URL:
`https://github.com/Murtzl/ha-dock-firmware/blob/main/homeassistant/blueprints/automation/ha_dock_notify.yaml`

### b) From your own automations: script blueprint "Show a message"

Import it once (`.../blueprints/script/ha_dock_message.yaml`, same address with `script` instead of `automation`), create a script from it, pick the dock's message entity. Optional *Read out loud with* a TTS entity and the dock speaker: the dock then also reads the message out loud. After that, in any automation:

```yaml
actions:
  - action: script.ha_dock_message      # the name you gave the script
    data:
      title: Mail
      message: Parcel at the front door
      chime: true                       # optional, otherwise the script default
      seconds: 0                        # optional, 0 = until tapped
```

### c) Directly, without a blueprint

The entity *Nachricht* (`text.ha_dock_nachricht`) takes plain text or JSON:

```yaml
actions:
  - action: text.set_value
    target:
      entity_id: text.ha_dock_nachricht
    data:
      value: '{"title":"Trash","message":"Put the bin out","seconds":0,"chime":true,"led":true}'
```

Empty text (`value: ""`) hides it. Plain text (`value: Hello`) shows the message without title and gong, with LEDs, so you can type something straight from the dashboard. At most 255 bytes including the JSON (umlauts count twice, emoji four times; the dock drops longer text). The blueprints shorten automatically.

There are also ESPHome actions: `esphome.ha_dock_nachricht` (titel, nachricht), `esphome.ha_dock_nachricht_erweitert` (+ sekunden, ton, led) and `esphome.ha_dock_nachricht_aus`.

### Was it read?

The event entity *Nachricht* (`event.ha_dock_nachricht`) reports `acknowledged` (tapped) or `expired` (time ran out). Example: if nobody dismissed the message within 15 min, a push notification goes to the phone:

```yaml
actions:
  - action: script.ha_dock_message
    data:
      title: Medication
      message: Take the evening pill
  - wait_for_trigger:
      - trigger: state
        entity_id: event.ha_dock_nachricht
    timeout: "00:15:00"
  - if:
      - condition: template
        value_template: >-
          {{ wait.trigger is none
             or wait.trigger.to_state.attributes.event_type != 'acknowledged' }}
    then:
      - action: notify.mobile_app_my_phone
        data:
          message: Evening pill not confirmed yet
```

## 4. Dashboard

![The dashboard (example values)](dashboard/screenshot_en.png)

1. Find your dock's prefix (see above, e.g. `ha_dock_1a2b3c_`).
2. Open `dashboard/ha_dock_dashboard_en.yaml` in a text editor and replace every `DOCK_` with your prefix (find and replace, all).
3. *Settings → Dashboards → Add dashboard → New dashboard from scratch*, open it, pencil, ⋮ → *Raw configuration editor*, replace everything with the file's content, *Save*.

Built-in cards only, no HACS, Home Assistant 2024.10 or newer. Sections: status (battery, charging, Wi-Fi, battery history 48 h), room climate (24 h), voice assistant (Assist state, microphone, speaker, wake word), message (type, test, hide, history), device (LEDs, big clock, *Nur Events*, firmware, restart).

`dashboard/ha_dock_card_en.yaml` is a single card (battery, temperature, humidity, Assist, volume, message) for an existing dashboard: *Add card → Manual*.

## 5. All entities of the dock

| Entity | Name | Note |
|---|---|---|
| `sensor.…_akku` / `_akkuspannung` | battery, battery voltage | % and V |
| `binary_sensor.…_ladt` / `_usb_angeschlossen` | charging, USB connected | |
| `sensor.…_temperatur` / `_luftfeuchtigkeit` | room climate (SHT40) | |
| `binary_sensor.…_mikrofon_stumm` | microphone muted | hardware mute |
| `media_player.…_lautsprecher` | speaker | music, TTS, volume |
| `assist_satellite.…_assist_satellite` | Assist | created by Home Assistant |
| `select.…_assistant` / `_wake_word` | assistant, wake word | created by Home Assistant |
| `text.…_nachricht` | message | from 2.2 |
| `event.…_nachricht` | message | `acknowledged`, `expired`, from 2.2 |
| `event.…_taste_1` … `_3` | buttons 1–3 | `short`, `long` |
| `light.…_status_leds` | status LEDs | the firmware takes over again at the next status change |
| `switch.…_grosse_uhr_im_ruhemodus` | big clock when idle | |
| `switch.…_nur_events` / `_nur_events_lang` | events only | buttons only report to HA |
| `sensor.…_wlan_signal` / `_laufzeit`, `button.…_neustart` | diagnostics | |
| `update.…_firmware` | firmware | only after installing with the web installer |
