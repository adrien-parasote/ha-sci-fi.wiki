# 🪵🔥 Stove card

**`custom:sci-fi-stove`** — Dedicated card for a pellet stove.

> [!NOTE]
> Based on [fumis integration](https://github.com/maheus/fumis_integration) by [maheus](https://github.com/maheus).

> [!TIP]
> The card works with the Home Assistant core **fumis** integration, which provides the climate, switch, number and sensor entities used below (it also still works with the `maheus/fumis_integration` custom integration).

---

## Features

- Graphical stove state (cool / heat / off)
- Internal pellet quantity + optional storage counter with alert thresholds
- Sensor display: state, pressure, time to service, temperatures, power, fan speed
- Actions: HVAC mode, target temperature, eco mode (switch, or climate preset when no switch is configured)
- Optional power level and fan speed wheels
- Diagnostics: door open, alert and error lines under the status
- "Wear" view (opened from an icon in the header) with the stove usage counters

---

## Screenshots

<details>
<summary>Show</summary>

<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/stove_1.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/stove_2.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/stove_3.jpeg" width="300">

</details>

---

## Configuration

> [!TIP]
> This card can be configured through the HA UI editor.

### Minimal

```yaml
type: custom:sci-fi-stove
entity: climate.my_stove
```

### Full

```yaml
type: custom:sci-fi-stove
entity: climate.my_stove
sensors:
  sensor_actual_power: sensor.stove_actual_power
  sensor_power: sensor.stove_power
  sensor_combustion_chamber_temperature: sensor.stove_combustion_temp
  sensor_inside_temperature: sensor.stove_room_temp
  sensor_pellet_quantity: sensor.stove_pellet_quantity
  sensor_status: binary_sensor.stove_status
  sensor_fan_speed: sensor.stove_fan_speed
  sensor_pressure: sensor.stove_pressure
  sensor_time_to_service: sensor.stove_time_to_service
  sensor_door: binary_sensor.stove_door
  sensor_alert: sensor.stove_alert
  sensor_error: sensor.stove_error
  sensor_heating_time: sensor.stove_heating_time
  sensor_fuel_used: sensor.stove_fuel_used
  sensor_igniter_starts: sensor.stove_igniter_starts
  sensor_misfires: sensor.stove_misfires
  sensor_overheatings: sensor.stove_overheatings
switch_eco_mode: switch.stove_eco_mode
number_power_level: number.stove_power_level
number_fan_speed: number.stove_fan_speed
pellet_quantity_threshold: 0.4
storage_counter: counter.pellet_stock
storage_counter_threshold: 0.07
```

### Options

| Name | Type | Required | Description | Default |
|---|---|---|---|---|
| `type` | String | ✅ | `custom:sci-fi-stove` | |
| `entity` | String | ✅ | Stove `climate` entity ID | |
| `sensors` | Object | | Additional stove sensors | |
| `pellet_quantity_threshold` | Float | | Internal pellet alert threshold (0–1) | `0.1` |
| `switch_eco_mode` | String | | Eco mode `switch` entity. Shows an Eco toggle button; without it, the card falls back to the climate presets (if the climate entity has any) | |
| `number_power_level` | String | | `number` / `input_number` entity for the power level. Adds a power wheel | |
| `number_fan_speed` | String | | `number` / `input_number` entity for the fan speed. Adds a fan wheel | |
| `storage_counter` | String | | Pellet bag counter entity | |
| `storage_counter_threshold` | Float | | Storage counter alert threshold (0–1) | `0.1` |

### `sensors` options

| Name | Type | Description |
|---|---|---|
| `sensor_actual_power` | String | Rendered power sensor |
| `sensor_power` | String | Power consumption sensor |
| `sensor_combustion_chamber_temperature` | String | Combustion chamber temp |
| `sensor_inside_temperature` | String | Room temperature |
| `sensor_pellet_quantity` | String | Internal pellet level (0–100%) |
| `sensor_status` | String | Stove status entity (`sensor.*_detailed_stove_status` with the core integration, or the `binary_sensor` of the custom one) |
| `sensor_fan_speed` | String | Fan speed sensor |
| `sensor_pressure` | String | Pressure sensor |
| `sensor_time_to_service` | String | Time to service sensor |
| `sensor_door` | String | Door `binary_sensor` |
| `sensor_alert` | String | Alert sensor (`none` when quiet) |
| `sensor_error` | String | Error sensor (`none` when quiet) |
| `sensor_heating_time` | String | Wear counter: heating time |
| `sensor_fuel_used` | String | Wear counter: fuel used |
| `sensor_igniter_starts` | String | Wear counter: igniter starts |
| `sensor_misfires` | String | Wear counter: misfires |
| `sensor_overheatings` | String | Wear counter: overheatings |

---

## Power level and fan speed

`number_power_level` and `number_fan_speed` each add a wheel next to the temperature wheel. Both accept a `number` or `input_number` entity, and the wheel range comes from the entity's `min`, `max` and `step`. A change is sent to Home Assistant shortly after your last choice. The wheel is shown disabled when the entity is `unavailable` or `unknown`, and hidden when the entity does not exist.

> [!NOTE]
> With the core fumis integration, the fan speed entity is disabled by default. Enable it in Home Assistant (Settings → Devices → your stove → "Fan speed" → Enable), otherwise the fan wheel does not appear.

## Diagnostics

With `sensor_door`, `sensor_alert` and `sensor_error`, the card shows a line under the status when the door is open, an alert is active or an error is reported. Nothing is shown when everything is fine. If the door is open and the alert is `door_open` too, a single line is shown.

## Wear

As soon as one of the wear counters (`sensor_heating_time`, `sensor_fuel_used`, `sensor_igniter_starts`, `sensor_misfires`, `sensor_overheatings`) is configured, a small wrench icon appears at the right of the card name. Tap it to open the **Wear** view, which replaces the card body and lists the counters; tap again to go back. It is closed by default. Numeric values are rounded to one decimal (for example `104.5 h`). A counter whose entity is missing or unavailable shows `—`.

---

## Pellet storage counter automation

Auto-decrement your counter when the stove is refilled:

```yaml
alias: Pellet stock management
triggers:
  - trigger: state
    entity_id: sensor.stove_pellet_quantity
conditions:
  - condition: numeric_state
    entity_id: sensor.stove_pellet_quantity
    above: 99
actions:
  - action: counter.decrement
    target:
      entity_id: counter.pellet_stock
mode: single
```
