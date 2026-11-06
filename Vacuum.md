# 🖲 Vacuum card

**`custom:sci-fi-vacuum`** — Full-featured vacuum control card with live map and room shortcuts.

---

## Features

- Battery + mop intensity in the header (battery turns amber below 30 %, red below 20 %)
- Fan speed dropdown in the header (shown when the vacuum reports a fan speed; lists the speeds it supports)
- State animation (cleaning / docked / sleeping / returning)
- Clean area and duration sensors
- Live map image (if camera sensor provided)
- Action bar: start, pause, stop, return to base
- Room shortcuts (segment cleaning)
- Several vacuums supported — previous / next arrows at the bottom switch between them
- A toast confirms each command or shows the error

---

## Screenshots

<details>
<summary>Show</summary>

<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/vacuum.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/vacuum_edit_1.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/vacuum_edit_2.jpeg" width="300">

</details>

---

## Configuration

> [!TIP]
> This card can be configured through the HA UI editor.

### Minimal

```yaml
type: custom:sci-fi-vacuum
vacuums:
  - entity: vacuum.my_vacuum
```

### Full

```yaml
type: custom:sci-fi-vacuum
vacuums:
  - entity: vacuum.my_vacuum
    start: true
    pause: true
    stop: true
    return_to_base: true
    sensors:
      current_clean_area: sensor.vacuum_clean_area
      current_clean_duration: sensor.vacuum_clean_duration
      battery: sensor.vacuum_battery
      mop_intensite: sensor.vacuum_mop
      map: image.vacuum_live_map
    shortcuts:
      service: vacuum.send_command
      command: app_segment_clean
      description:
        - name: Kitchen + Living room
          icon: mdi:silverware-fork-knife
          segments:
            - 1
            - 2
        - name: Bedroom
          icon: mdi:bed
          segments:
            - 3
```

### Options — root

| Name | Type | Required | Description |
|---|---|---|---|
| `type` | String | ✅ | `custom:sci-fi-vacuum` |
| `vacuums` | List\<Object\> | ✅ | List of vacuum configurations |

### Options — `vacuums`

| Name | Type | Required | Description | Default |
|---|---|---|---|---|
| `entity` | String | ✅ | Vacuum entity ID | |
| `start` | Boolean | | Show start button | `true` |
| `pause` | Boolean | | Show pause button | `true` |
| `stop` | Boolean | | Show stop button | `true` |
| `return_to_base` | Boolean | | Show return-to-base button | `true` |
| `sensors` | Object | | Sensor entity map. Sensors that do not exist are simply hidden; without `map` the card shows "No map defined" | |
| `shortcuts` | Object | | Room shortcut config | |

### `sensors` options

| Name | Type | Description |
|---|---|---|
| `current_clean_area` | String | Sensor — current clean area |
| `current_clean_duration` | String | Sensor — current clean duration |
| `battery` | String | Sensor — battery % |
| `mop_intensite` | String | Sensor — mop intensity |
| `map` | String | `image` entity — live map |

### `shortcuts` options

| Name | Type | Required | Description |
|---|---|---|---|
| `service` | String | ✅ | Service to call, as `domain.service` (e.g. `vacuum.send_command`). Without it, shortcut buttons do nothing |
| `command` | String | | Command sent with the segments (default `app_segment_clean`) |
| `description[]` | List | | Shortcut entries (one button each) |
| `description[].name` | String | | Shortcut display name |
| `description[].icon` | String | | `mdi:` icon (default `mdi:broom`) |
| `description[].segments` | List\<Number\> | | Room segment IDs |

The call sent is `<service>` with `entity_id`, `command` and `params: [{ segments: [...] }]`.
