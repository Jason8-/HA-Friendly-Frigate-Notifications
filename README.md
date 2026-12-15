# HA Friendly Frigate Notification Blueprints

Home Assistant automation blueprints designed for **[HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer)** and Frigate NVR.

> **Companion Card:** These blueprints pair with the [**HA Friendly Frigate Viewer**](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer) Lovelace card (`ha-friendly-frigate-viewer_doorbell-card`), though they can also deep-link to any Home Assistant dashboard view.

---

## Included Blueprints

### 1. Doorbell Call Notification (`ha-friendly-frigate-viewer_doorbell-call.yaml`)
Sends high-priority "incoming call" style mobile notifications with a live camera preview when your doorbell is pressed, deep-linking straight into the live two-way audio view of **HA Friendly Frigate Viewer**.

- **Works with `binary_sensor` or `event` doorbell entities** (filters out `unavailable` / `unknown` / `off` state transitions).
- **High-priority phone alerts:** Android (`ttl: 0`, `priority: high`, `channel: Friendly Frigate Doorbell Alert`, `importance: max`) & iOS (`interruption-level: time-sensitive`).
- **Live Camera Preview:** Attaches your Frigate `camera.*` entity directly to the notification.
- **Instant Live View Deep-Link:** Tapping the notification or **Answer / Live View** opens your dashboard path (e.g. `/lovelace/doorbell?live=1`).
- **Built-in Cooldown:** Prevents duplicate alerts from rapid button presses (`cooldown_seconds`).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJason8-%2FHA-Friendly-Frigate-Notifications%2Fblob%2Fmain%2Fha-friendly-frigate-viewer_doorbell-call.yaml)

<details>
<summary>Doorbell Call Notification Inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `doorbell_sensor` | Yes | — | `binary_sensor.*` or `event.*` entity triggered when the doorbell is pressed |
| `camera_entity` | Yes | — | Frigate `camera.*` entity to attach as a live preview in the notification |
| `notify_devices` | Yes | — | One or more Home Assistant Companion App mobile devices (`notify.mobile_app_<device_name_slug>`) |
| `dashboard_path` | No | `/lovelace/doorbell?live=1` | Relative Home Assistant path to the view containing the [HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer) card |
| `notification_title` | No | `Doorbell Ringing` | Title shown on phone alerts |
| `notification_message` | No | `Someone is at the door. Tap to open live view & talk.` | Body text shown on phone alerts |
| `cooldown_seconds` | No | `15` | Cooldown period (`0–120`s) to prevent duplicate notifications |

</details>

---

### 2. Cast Camera to Smart Displays (`ha-friendly-frigate_cast-to-displays.yaml`)
Automatically casts a live camera stream to Google Home / Nest Hub displays when Frigate detects activity, and stops casting once activity clears and an optional linger period expires.

- **Event-driven (no polling):** Waits for Frigate `*_active_count` / `binary_sensor` activity to clear with a configurable `linger_seconds` and `max_cast_minutes` safety timeout.
- **Zone & sub-label filtering:** Select zone-specific Frigate sensors or gate with `required_zone_sensors`, and suppress casting for known faces/pets via `sub_label_sensors` + `ignored_sub_labels`.
- **Respects busy displays:** Skips displays already `playing` other media and only turns off displays this automation started.
- **Optional quiet-hours muting:** Can mute selected displays while casting based on a condition entity (e.g., room light `off`) and restore their prior mute state afterward.
- **Supports `webrtc.dash_cast` or `camera.play_stream`.**

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJason8-%2FHA-Friendly-Frigate-Notifications%2Fblob%2Fmain%2Fha-friendly-frigate_cast-to-displays.yaml)

<details>
<summary>Cast Camera to Smart Displays Inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `activity_sensors` | Yes | — | Frigate `*_active_count` sensors or `binary_sensor` activity entities (camera- or zone-level) |
| `required_zone_sensors` | No | `[]` | Optional Frigate zone sensors; at least one must be active to start casting |
| `sub_label_sensors` | No | `[]` | Optional Frigate recognition sensors (e.g. `last_recognized_face`, `*_object_classification`) |
| `ignored_sub_labels` | No | `[]` | Sub-label values (e.g. `Alex`, `Buddy`) that suppress casting when matched |
| `cast_displays` | Yes | — | Google Cast `media_player` displays |
| `cast_method` | No | `webrtc_dash_cast` | `webrtc_dash_cast` (low-latency RTSP/WebRTC) or `camera_play_stream` |
| `stream_url` | No | `""` | RTSP / go2rtc URL for `webrtc.dash_cast` |
| `camera_entity` | No | `""` | Frigate `camera.*` entity for `camera.play_stream` |
| `skip_busy_displays` | No | `true` | Skip displays already `playing` and only turn off displays cast by this automation |
| `mute_condition_entity` | No | `""` | Optional entity that enables muting during cast when matching `mute_condition_state` |
| `mute_condition_state` | No | `off` | State that activates quiet muting |
| `mute_displays` | No | `[]` | Displays to mute during quiet casts |
| `linger_seconds` | No | `10` | Seconds (`0–120`s) to keep stream visible after activity clears |
| `max_cast_minutes` | No | `5` | Safety timeout (`1–30` min) |

</details>

---

### 3. Detection Notification (`ha-friendly-frigate_ai-notification.yaml`)
Triggers from Frigate Review Items (`frigate/reviews`) so notifications automatically follow your Frigate `review.alerts` / `review.detections` recording rules. Sends an **instant** mobile alert with the event snapshot (`<Trigger> at <Camera/Zone>`), then silently updates **in-place** when Frigate publishes a description.

- **Mirrors Frigate recording rules:** Filter by `alert` and/or `detection` review severity (including escalations from `detection` to `alert`).
- **Known face/pet suppression:** Add any number of `ignored_sub_labels` (e.g. `Alex`, `Buddy`); suppresses alerts immediately or auto-dismisses if recognized mid-event.
- **Instant alert + in-place update:** Uses Android `tag` (`alert_once: true`) and iOS `apns-collapse-id` so phones update the existing notification instead of ringing twice.
- **Clear trigger & location titles:** Formats titles as `<Object> at <Camera>` (or `<Camera> (<Zone>)` when zones are present).
- **Smart deep-linking:** Opens `?live=1` while active and `?event=<id>` once the event ends (`View Event Clip`).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJason8-%2FHA-Friendly-Frigate-Notifications%2Fblob%2Fmain%2Fha-friendly-frigate_ai-notification.yaml)

<details>
<summary>Detection Notification Inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `camera_entity` | Yes | — | Frigate `camera.*` entity to monitor (reads `camera_name` & `friendly_name` automatically) |
| `review_severities` | No | `alert` | Frigate review severities to notify on (`alert`, `detection`) |
| `tracked_labels` | No | `[]` | Optional further filter on object labels (empty = all labels allowed by Frigate review config) |
| `ignored_sub_labels` | No | `[]` | Sub-labels / known faces (e.g. `Alex`, `Buddy`) to suppress or auto-dismiss |
| `notify_devices` | Yes | — | Home Assistant Companion App mobile devices |
| `dashboard_path` | No | `/lovelace/doorbell` | Dashboard path for deep-linking |
| `reviews_topic` | No | `frigate/reviews` | Frigate reviews MQTT topic |
| `events_topic` | No | `frigate/events` | Frigate events MQTT topic |
| `tracked_object_topic` | No | `frigate/tracked_object_update` | Frigate tracked object update MQTT topic |
| `description_wait_seconds` | No | `45` | Timeout (`5–180`s) waiting for Frigate event description |

</details>

---

## Related Project
- **[HA Friendly Frigate Viewer](https://github.com/Jason8-/HA_Friendly_Frigate_Viewer)** — Google Home / Nest-style Lovelace doorbell & camera card for Home Assistant + Frigate with two-way audio, timeline, calendar, and optional AI.

## License
[MIT](LICENSE)
