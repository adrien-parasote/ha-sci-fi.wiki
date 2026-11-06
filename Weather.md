# 🌦️ Weather card

**`custom:sci-fi-weather`** — Current conditions, alerts, hourly chart and daily forecast.

> [!NOTE]
> Chart.js is **bundled** — no CDN, works fully offline.

> [!NOTE]
> Credits: [basmilius](https://github.com/basmilius) for the [weather icons](https://github.com/basmilius/weather-icons).

---

## Features

- Animated condition icon (day / night), current condition and temperature, clock and date
- Today summary: cloud cover, precipitation, rain / frost / snow chances (read from extra sensors, see below)
- Optional alert banner (yellow / orange / red) listing each active phenomenon
- Hourly Chart.js graph with a dropdown to switch between temperature, precipitation and wind speed
- Daily forecast row (tap a day to show its hourly data in the chart)
- Animated weather icons are drawn inside the card; they do not appear in the HA icon picker (they cannot be drawn there) but existing configurations are unaffected

---

## Screenshots

<details>
<summary>Show</summary>

<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/weather.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/weather_edit.jpeg" width="300">

</details>

---

## Configuration

> [!TIP]
> This card can be configured through the HA UI editor.

### Minimal

```yaml
type: custom:sci-fi-weather
weather_entity: weather.home
```

### Full

```yaml
type: custom:sci-fi-weather
header_message: "Weather"
weather_entity: weather.home
weather_daily_forecast_limit: 5
chart_first_kind_to_render: temperature
alert:
  entity_id: sensor.weather_alert
  state_green: ok
  state_yellow: low
  state_orange: medium
  state_red: high
```

### Options

| Name | Type | Required | Description | Default |
|---|---|---|---|---|
| `type` | String | ✅ | `custom:sci-fi-weather` | |
| `weather_entity` | String | ✅ | HA weather entity ID | |
| `header_message` | String | | Card header text (hidden when empty) | |
| `weather_daily_forecast_limit` | Integer | | Number of forecast days (1–15 in the editor) | `5` |
| `chart_first_kind_to_render` | String | | Chart shown first: `temperature`, `precipitation`, or `wind` (`wind_speed` also accepted; unknown values fall back to `temperature`) | `temperature` |
| `alert` | Object | | Alert banner configuration | |

### Today summary sensors

The five summary values come from sensors named after your weather entity: for `weather.home` the card reads `sensor.home_cloud_cover`, `sensor.home_daily_precipitation`, `sensor.home_rain_chance`, `sensor.home_freeze_chance` and `sensor.home_snow_chance`. A missing sensor shows `0`.

### `alert` options

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | String | ✅ | HA sensor entity that holds the alert state |
| `state_green` | String | | State value that maps to green (no alert; the banner is hidden) |
| `state_yellow` | String | | State value that maps to yellow (low alert) |
| `state_orange` | String | | State value that maps to orange (medium alert) |
| `state_red` | String | | State value that maps to red (high alert) |

The banner lists every attribute of the alert entity whose value equals the yellow / orange / red state (the attribute name is the phenomenon, e.g. `canicule`). Values are matched exactly, there are no defaults.
