# ⬡ Hexa-Tiles Card

**`custom:sci-fi-hexa-tiles`** — Main dashboard card with hexagonal tiles.

Each tile shows an entity state, an aggregated kind state (e.g. "any light on?"), or a weather summary. Clicking a tile uses HA-native navigation to a dashboard view.

---

## Features

- Header with the connected user's photo, zone badge, name and a welcome message
- Weather tile (condition icon + temperature + optional alert banner)
- Custom tiles:
  - **standalone** → tracks a single entity
  - **kind** → aggregates entities of a given domain type
- Visibility filter per person
- Tiles fill the card width (2 columns on mobile, more on wide cards) and the grid is padded with empty hexagons to fill the screen height

> [!NOTE]
> Requires the default HA `sun.sun` entity for weather tile rendering (day/night phase).

---

## Screenshots

<details>
<summary>Show</summary>

<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/hexa.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/hexa_edit_1.jpeg" width="300">
<img src="https://github.com/adrien-parasote/ha-sci-fi/blob/main/screenshot/hexa_edit_2.jpeg" width="300">

</details>

---

## Configuration

> [!TIP]
> This card can be configured through the HA UI editor.

### Minimal

```yaml
type: custom:sci-fi-hexa-tiles
```

### Full

```yaml
type: custom:sci-fi-hexa-tiles
header_message: "Hey, welcome back!"
weather:
  activate: true
  weather_entity: weather.home
  weather_alert_entity: sensor.weather_alert
  link: weather
  state_green: "vert"
  state_yellow: "jaune"
  state_orange: "orange"
  state_red: "rouge"
tiles:
  - entity: light.living_room
    standalone: true
    name: Lights
    active_icon: mdi:lightbulb-on-outline
    inactive_icon: mdi:lightbulb-outline
    state_on:
      - "on"
    link: lights
  - entity_kind: vacuum
    name: Vacuum
    active_icon: sci:vacuum-clean
    inactive_icon: sci:vacuum-sleep
    link: vacuum
    visibility:
      - person.john
```

### Options — root

| Name | Type | Required | Description | Default |
|---|---|---|---|---|
| `type` | String | ✅ | `custom:sci-fi-hexa-tiles` | |
| `header_message` | String | | Welcome text displayed in the header | `Hey, Welcome Back!` |
| `weather` | Object | | Weather tile config | |
| `tiles` | List\<Object\> | | Custom tile definitions | `[]` |

### Options — `weather`

| Name | Type | Required | Description | Default |
|---|---|---|---|---|
| `activate` | Boolean | | Show the weather tile | `false` |
| `weather_entity` | String | ✅ if activate | HA weather entity | |
| `weather_alert_entity` | String | | Alert sensor entity ID | |
| `link` | String | | Navigation path on click (e.g. `weather`) | |
| `state_green` | String | | Entity state value mapping to green (no alert) | `vert` |
| `state_yellow` | String | | Entity state value mapping to yellow | `jaune` |
| `state_orange` | String | | Entity state value mapping to orange | `orange` |
| `state_red` | String | | Entity state value mapping to red | `rouge` |

> [!NOTE]
> `state_green/yellow/orange/red` must match the state strings returned by your alert sensor entity (case-insensitive). Defaults match Météo-France vigilance. An unrecognised state is treated as green.

When the level is not green, the weather tile border takes the alert colour and a banner names the active phenomena (read from the sensor's attributes whose value is yellow/orange/red; falls back to the sensor state). Green shows no banner.

### Options — `tiles[]`

| Name | Type | Required | Description |
|---|---|---|---|
| `entity` | String | | Entity ID (for `standalone` tiles) |
| `entity_kind` | String | | Domain type for aggregated tiles (e.g. `light`, `climate`, `vacuum`) |
| `standalone` | Boolean | | single entity (uses `entity`) unless set to `false`, in which case the tile aggregates by `entity_kind` | `true` when `entity` is set |
| `name` | String | | Display label |
| `active_icon` | String | | `mdi:` or `sci:` icon when active/on |
| `inactive_icon` | String | | `mdi:` or `sci:` icon when inactive/off |
| `state_on` | List\<String\> | | State values considered active (default: `on`; media players also count `playing` / `paused`) |
| `link` | String | | Navigation target (Lovelace view name, e.g. `lights`, or an `http(s)` URL opened in a new tab). With neither `link` nor `tap_action`, a tile with an `entity` opens its more-info dialog |
| `entities_to_exclude` | List\<String\> | | Entity IDs to ignore in kind aggregation |
| `visibility` | List\<String\> | | Person entity IDs — tile only shown for these persons |
| `tap_action` | Object | | Full LovelaceAction override (overrides `link`). Runs at once, with no confirmation step |
| `hold_action` | Object | | LovelaceAction fired by a 500 ms hold. Without it, a hold opens the more-info dialog of `entity`; `action: none` disables the hold |
| `double_tap_action` | Object | | LovelaceAction fired by a second tap within 250 ms. ⚠ While it is set (and not `none`), every single tap waits 250 ms before it leaves |
| `state_error` | String | | Entity state shown as an error (red tile + alert mark). The tile still acts normally in that state |
| `states` | Map | | Per-state style of a `standalone` tile — see [Quick actions](#quick-actions) |
| `subtitle` | String | | Second line under the name, when the current state carries no `label` |
| `pending_timeout` | Number | | Seconds a toggle waits for the entity to change before showing the "No change" mark (default `30`, max `86400`) |

---

## Quick actions

Standalone tiles can act as one-tap remote buttons (a gate, a light, an EV charger): a tap runs `tap_action` immediately, the tile shows that the command is in progress, and it tells you when nothing happened.

### Example

```yaml
type: custom:sci-fi-hexa-tiles
tiles:
  - standalone: true
    entity: cover.portail
    name: Portail
    tap_action: { action: toggle }
    states:
      "closed": { color: "var(--sf-accent-on)", icon: mdi:gate, label: Fermé }
      "open":   { color: "var(--sf-error)", icon: mdi:gate-open, label: Ouvert }
  - standalone: true
    entity: light.zbmini_l_dressing_parent
    name: Lumière
    subtitle: Chambre parents
    tap_action: { action: toggle }
    states:
      "on":  { color: "var(--sf-warning)", icon: mdi:lightbulb-on }
      "off": { icon: mdi:lightbulb-outline }
  - standalone: true
    entity: switch.mureva_evlink
    name: Charge
    subtitle: Voiture
    tap_action: { action: toggle }
    states:
      "on":  { color: "var(--sf-accent-on)", icon: mdi:ev-station, label: En charge }
      "off": { icon: mdi:ev-plug-type2, label: Charge terminée }
```

> [!WARNING]
> Quote the state keys. In YAML, a bare `on` / `off` is read as a boolean, not as the string `"on"` / `"off"` the entity reports, and the style would never apply.

### Options — `tiles[].states.<state>`

The key must be **strictly equal** to the entity state, case included (the editor shows the current state above the list to help you). Each entry is optional:

| Name | Type | Description |
|---|---|---|
| `color` | String | Any CSS colour (`"#00ff9d"`, `red`, `"var(--sf-accent-on)"`) for the border, icon, name and second line |
| `icon` | String | `mdi:` or `sci:` icon while this state is current (otherwise the usual `active_icon` / `inactive_icon`) |
| `label` | String | Second line while this state is current (takes precedence over `subtitle`) |

A state with no matching key renders as before. Aggregated tiles (`entity_kind`) ignore `states`.

### Behaviour

- **Second line** — in order: `Unavailable` when the entity is missing or `unavailable`, else the current state's `label`, else `subtitle`. Long text is cut with an ellipsis.
- **Pending** — after a `toggle`, every tile of that entity blinks between its state colour and light blue (one round trip every two seconds) until the state changes. If it has not changed after `pending_timeout` seconds, the tile shows a yellow "No change" mark and a toast `<name> : No change`.
- **No lock** — nothing is blocked while pending: each tap is sent (open the gate, stop it halfway, close it again), and each toggle restarts the wait.
- **Moving** — an entity in `opening` / `closing` blinks the same way, with no timeout.
- **Error** — a missing or `unavailable` entity, or one in `state_error`, turns the tile red with an alert mark. Missing or `unavailable`, a tap does nothing and shows the toast `<name> : Unavailable`; a hold on an `unavailable` entity still opens more-info.
- **Reduced motion** — with the OS "reduce motion" setting, a pending tile shows a fixed light-blue dashed border instead of blinking.
- Keyboard: `Enter` / `Space` act as a tap (never a double tap).

> [!TIP]
> In the UI editor, each tile has an **Actions** section: subtitle, pending timeout, tap / hold / double tap actions, and the per-state styles (**Add state**).

