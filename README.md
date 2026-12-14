# HA Friendly Frigate Doorbell Notification Blueprint

A Home Assistant automation blueprint that sends high-priority "incoming call" style mobile notifications with a live camera preview when your doorbell is pressed, deep-linking straight into the live two-way audio view of **[HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer)**.

> **Companion Card:** This blueprint is designed for use with the [**HA Friendly Frigate Viewer**](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer) Lovelace card (`ha-friendly-frigate-viewer_doorbell-card`), though it can also deep-link to any Home Assistant dashboard view.

---

## Features
- **Works with `binary_sensor` or `event` doorbell entities** (filters out `unavailable` / `unknown` / `off` state transitions).
- **High-priority phone alerts:**
  - **Android:** Uses `ttl: 0`, `priority: high`, `channel: Doorbell`, and `importance: max` to wake the device immediately.
  - **iOS:** Uses `interruption-level: time-sensitive`.
- **Live Camera Preview:** Attaches your Frigate `camera.*` entity directly to the notification.
- **Instant Live View Deep-Link:** Tapping the notification or the **Answer / Live View** action button opens your dashboard path (e.g. `/lovelace/doorbell?live=1`), which automatically switches the HA Friendly Frigate Viewer card to unmuted Live View.
- **Built-in Cooldown:** Prevents duplicate alerts from rapid button presses (`cooldown_seconds`).

---

## Import Blueprint

Click the button below to import [`ha-friendly-frigate-viewer_doorbell-call.yaml`](ha-friendly-frigate-viewer_doorbell-call.yaml) directly into Home Assistant:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJason8-%2FHA-Friendly-Frigate-Doorbell-Notification%2Fblob%2Fmain%2Fha-friendly-frigate-viewer_doorbell-call.yaml)

Or import manually via **Settings → Automations & Scenes → Blueprints → Import Blueprint**:
```
https://github.com/Jason8-/HA-Friendly-Frigate-Doorbell-Notification/blob/main/ha-friendly-frigate-viewer_doorbell-call.yaml
```

---

## Blueprint Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `doorbell_sensor` | Yes | — | `binary_sensor.*` or `event.*` entity triggered when the doorbell is pressed |
| `camera_entity` | Yes | — | Frigate `camera.*` entity to attach as a live preview in the notification |
| `notify_devices` | Yes | — | One or more Home Assistant Companion App mobile devices (`notify.mobile_app_<device_name_slug>`) |
| `dashboard_path` | No | `/lovelace/doorbell?live=1` | Relative Home Assistant path to the view containing the [HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer) card |
| `notification_title` | No | `Doorbell Ringing` | Title shown on phone alerts |
| `notification_message` | No | `Someone is at the door. Tap to open live view & talk.` | Body text shown on phone alerts |
| `cooldown_seconds` | No | `15` | Cooldown period (`0–120`s) to prevent duplicate notifications |

---

## Related Project
- **[HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer)** — Google Home / Nest-style Lovelace doorbell & camera card for Home Assistant + Frigate with two-way audio, timeline, calendar, and optional AI.

## License
[MIT](LICENSE)
