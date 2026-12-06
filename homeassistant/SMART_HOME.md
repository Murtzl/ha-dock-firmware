# Smart-Home-Extras: Sprachassistent, Timer, Nachrichten, Dashboard

Ab Firmware **2.2**. Alles hier ist optional: Das Dock läuft auch ohne. Was du brauchst, liegt in `firmware/homeassistant/`:

| Datei | Wofür |
|---|---|
| `dashboard/ha_dock_dashboard_de.yaml` | Fertiges Dashboard (Status, Akku, Raumklima, Assist, Nachrichten, Einstellungen) |
| `dashboard/ha_dock_card_de.yaml` | Eine kompakte Karte für ein bestehendes Dashboard |
| `blueprints/script/ha_dock_message.yaml` | Skript „Nachricht aufs Dock“, aus jeder Automation aufrufbar |
| `blueprints/automation/ha_dock_notify.yaml` | „Wenn X passiert, zeig es am Dock“ ganz ohne YAML |
| `blueprints/automation/ha_dock_buttons.yaml` | Die drei Tasten frei belegen (kurz/lang) |
| `ha_dock_package.yaml` | Helfer für Wetter-Vorschau und Update-Zähler (Info-Seite) |

Die Entity-IDs in den Beispielen beginnen mit `ha_dock_`. Bei dir steht dort der Name deines Docks, z. B. `text.ha_dock_1a2b3c_nachricht` (Web-Installer) oder `text.ha_dock_v2_1_nachricht` (selbst gebaut). Du findest ihn unter *Einstellungen → Geräte & Dienste → ESPHome → HA Dock*.

## 1. Sprachassistent einrichten

Das Wake Word erkennt das Dock selbst (microWakeWord). Erst danach geht Audio an Home Assistant, das Spracherkennung, Antwort und Sprachausgabe übernimmt („Assist-Pipeline“).

**Schritt 1: Pipeline in Home Assistant** (*Einstellungen → Sprachassistenten*). Du hast drei Möglichkeiten:

| Weg | Spracherkennung / -ausgabe | Gut für |
|---|---|---|
| **Home Assistant Cloud** | Nabu Casa (Abo) | Einfachster Weg, versteht freie Sätze auf Deutsch sehr gut, schnell auch auf einem Raspberry Pi |
| **Lokal: Speech-to-Phrase + Piper** | Apps (früher Add-ons) „Speech-to-Phrase“ und „Piper“ | Komplett offline und schnell, versteht aber nur Befehle für deine Geräte (Licht an, Timer …), keine freien Fragen |
| **Lokal: Whisper + Piper** | Apps „Whisper“ und „Piper“ | Offline mit freien Sätzen. Auf einem Raspberry Pi 4 langsam (mehrere Sekunden), auf einem Mini-PC (z. B. Intel N100) gut |

Sprache **Deutsch** wählen. Wer ein Sprachmodell (z. B. OpenAI, Google, Ollama) als *Konversationsagent* einträgt, kann auch allgemeine Fragen stellen. Option *Bevorzugt lokale Verarbeitung* anlassen, dann laufen Gerätebefehle trotzdem lokal und schnell.

**Schritt 2: Dock zuordnen** (*Einstellungen → Geräte & Dienste → ESPHome → HA Dock*, Bereich *Konfiguration*):

- **Assistent:** die Pipeline aus Schritt 1 (oder *Bevorzugt*).
- **Aktivierungswort:** *Okay Nabu* (Standard), *Hey Jarvis* oder *Hey Mycroft*. Alle drei sind im Dock, umschalten geht ohne Neu-Flashen.
- **Ende der Frage erkennen:** *Standard*. Wird dir zu früh ins Wort gefallen: *Entspannt*.

**Schritt 3: Geräte freigeben.** Assist steuert nur, was unter *Einstellungen → Sprachassistenten → Freigeben* für Assist freigegeben ist. Gib Räume und Namen, wie du sie sagst („Licht im Wohnzimmer“).

**Test:** „Okay Nabu“ sagen, warten bis die LEDs blau pulsieren, dann „Wie spät ist es?“.

| LEDs | Bedeutung |
|---|---|
| blau, pulsiert | hört zu |
| violett, Lauflicht | denkt nach |
| cyan | antwortet |
| rot, ruhig | Mikrofon stumm (Touchfeld oben) |
| rot, blinkt | Fehler (z. B. Pipeline nicht erreichbar) |
| weiß, blinkt | Timer abgelaufen |
| gelb, pulsiert | Nachricht wartet |
| orange, langsam | lädt |

**Stumm schalten:** Das Touchfeld oben trennt das Mikrofon per Hardware von der Versorgung. Rote LED und Mikrofon-Symbol im Display zeigen das an, dann hört das Dock garantiert nichts.

**Lautstärke:** Entity *Lautsprecher* (Media Player) im Dashboard, oder per Sprache: „Lautstärke auf 30 Prozent“.

**Klappt nicht?**

- Reagiert nie auf das Wake Word: in der YAML `mic_channel: right` statt `left` (Platinen-Toleranz des Mikrofons), neu flashen.
- Löst zu oft von selbst aus: anderes Aktivierungswort probieren oder `wake_word_probability` erhöhen (z. B. `"0.99"`).
- Versteht falsch: in *Einstellungen → Sprachassistenten → Pipeline → ⋮ → Debug* steht, was erkannt wurde.

## 2. Timer per Sprache

„Okay Nabu, stell einen Timer auf 10 Minuten“, „Nudel-Timer 8 Minuten“, „Wie lange läuft der Timer noch?“, „Timer abbrechen“.

- Die Restzeit steht groß auf der Startseite (statt der Uhr, die rutscht klein nach rechts), bei mehreren Timern der kürzeste mit „2 TIMER“. Im Ruhemodus zeigt die große Uhr die Restzeit.
- Ist er abgelaufen: Einblendung „Timer“ mit Namen, LEDs blinken weiß, das Dock piept alle 2,5 s. **Eine Taste antippen** stellt den Alarm ab. Spätestens nach 3 min hört es von selbst auf (`timer_ring_max_s`), die Einblendung bleibt bis zum Antippen.
- Timer laufen im Dock. Nach einem Neustart sind sie weg.

## 3. Nachrichten aufs Display

Beispiele: Waschmaschine fertig, Post ist da, Tür steht offen, Müll rausbringen, Erinnerung an Medikamente.

Die Nachricht füllt das Display: Titel im schwarzen Balken (etwa 18 Zeichen), darunter bis zu 3 Zeilen Text (etwa 60 Zeichen, Wortumbruch automatisch, `\n` erzwingt eine neue Zeile). Sie hält das Display wach und bleibt, **bis jemand eine Taste antippt**, oder bis die eingestellten Sekunden um sind. Das Antippen blendet nur aus und löst keine Tasten-Aktion aus. Wahlweise mit Gong und gelb pulsierenden LEDs.

### a) Ohne YAML: Blueprint „Notify on the display“

*Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren* (oder die Datei nach `/config/blueprints/automation/ha_dock/` kopieren). Dann *Automation erstellen*: Entity wählen (z. B. Waschmaschine), Zustand (z. B. `off`), Dauer, Titel, Text, Gong. Mit *Wieder ausblenden* verschwindet die Nachricht von selbst, sobald der Zustand endet (Tür wieder zu).

Import-Link für das Feld *URL*:
`https://github.com/Murtzl/ha-dock-firmware/blob/main/homeassistant/blueprints/automation/ha_dock_notify.yaml`

### b) Aus eigenen Automationen: Skript-Blueprint „Show a message“

Einmal importieren (`.../blueprints/script/ha_dock_message.yaml`, gleiche Adresse mit `script` statt `automation`), Skript daraus erstellen, Nachricht-Entity des Docks wählen. Optional *Vorlesen mit* einer TTS-Entity und dem Dock-Lautsprecher: Dann liest das Dock die Nachricht zusätzlich vor. Danach in jeder Automation:

```yaml
actions:
  - action: script.ha_dock_message      # Name, den du dem Skript gegeben hast
    data:
      title: Post
      message: Paket liegt vor der Tür
      chime: true                       # optional, sonst Standard aus dem Skript
      seconds: 0                        # optional, 0 = bis Antippen
```

### c) Direkt, ohne Blueprint

Die Entity *Nachricht* (`text.ha_dock_nachricht`) nimmt Klartext oder JSON:

```yaml
actions:
  - action: text.set_value
    target:
      entity_id: text.ha_dock_nachricht
    data:
      value: '{"title":"Müll","message":"Biotonne rausstellen","seconds":0,"chime":true,"led":true}'
```

Leerer Text (`value: ""`) blendet aus. Klartext (`value: Hallo`) zeigt die Nachricht ohne Titel, ohne Gong, mit LEDs. Im Dashboard kannst du so direkt etwas eintippen. Maximal 255 Byte inklusive JSON (Umlaute zählen doppelt, Emojis vierfach; zu lange Texte verwirft das Dock). Die Blueprints kürzen automatisch passend.

Zusätzlich gibt es ESPHome-Aktionen: `esphome.ha_dock_nachricht` (titel, nachricht), `esphome.ha_dock_nachricht_erweitert` (+ sekunden, ton, led) und `esphome.ha_dock_nachricht_aus`.

### Wurde sie gelesen?

Die Event-Entity *Nachricht* (`event.ha_dock_nachricht`) meldet `acknowledged` (angetippt) oder `expired` (Zeit um). Beispiel: Hat in 15 min niemand die Nachricht weggetippt, kommt eine Push-Nachricht aufs Handy:

```yaml
actions:
  - action: script.ha_dock_message
    data:
      title: Medikamente
      message: Abendtablette nehmen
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
      - action: notify.mobile_app_mein_handy
        data:
          message: Abendtablette noch nicht bestätigt
```

## 4. Dashboard

![Das Dashboard (Beispielwerte)](dashboard/screenshot_de.png)

1. Präfix deines Docks herausfinden (siehe oben, z. B. `ha_dock_1a2b3c_`).
2. `dashboard/ha_dock_dashboard_de.yaml` in einem Texteditor öffnen und jedes `DOCK_` durch dein Präfix ersetzen (Suchen und Ersetzen, alle).
3. *Einstellungen → Dashboards → Dashboard hinzufügen → Neues Dashboard von Grund auf*, öffnen, Stift, ⋮ → *Raw-Konfigurationseditor*, alles durch den Dateiinhalt ersetzen, *Speichern*.

Nur Standard-Karten, keine HACS-Erweiterungen, ab Home Assistant 2024.10. Abschnitte: Status (Akku, Laden, WLAN, Akku-Verlauf 48 h), Raumklima (24 h), Sprachassistent (Assist-Status, Mikrofon, Lautsprecher, Aktivierungswort), Nachricht (eintippen, Test, Ausblenden, Verlauf), Gerät (LEDs, große Uhr, *Nur Events*, Firmware, Neustart).

`dashboard/ha_dock_card_de.yaml` ist eine einzelne Karte (Akku, Temperatur, Feuchte, Assist, Lautstärke, Nachricht) für ein bestehendes Dashboard: *Karte hinzufügen → Manuell*.

## 5. Alle Entities des Docks

| Entity | Name | Hinweis |
|---|---|---|
| `sensor.…_akku` / `_akkuspannung` | Akku, Akkuspannung | % und V |
| `binary_sensor.…_ladt` / `_usb_angeschlossen` | Lädt, USB angeschlossen | |
| `sensor.…_temperatur` / `_luftfeuchtigkeit` | Raumklima (SHT40) | |
| `binary_sensor.…_mikrofon_stumm` | Mikrofon stumm | Hardware-Mute |
| `media_player.…_lautsprecher` | Lautsprecher | Musik, TTS, Lautstärke |
| `assist_satellite.…_assist_satellite` | Assist | von Home Assistant angelegt |
| `select.…_assistant` / `_wake_word` | Assistent, Aktivierungswort | von Home Assistant angelegt |
| `text.…_nachricht` | Nachricht | ab 2.2 |
| `event.…_nachricht` | Nachricht | `acknowledged`, `expired`, ab 2.2 |
| `event.…_taste_1` … `_3` | Taste 1–3 | `short`, `long` |
| `light.…_status_leds` | Status-LEDs | überschreibt die Firmware beim nächsten Statuswechsel |
| `switch.…_grosse_uhr_im_ruhemodus` | Große Uhr im Ruhemodus | |
| `switch.…_nur_events` / `_nur_events_lang` | Nur Events | Tasten nur an HA melden |
| `sensor.…_wlan_signal` / `_laufzeit`, `button.…_neustart` | Diagnose | |
| `update.…_firmware` | Firmware | nur bei Installation über den Web-Installer |
