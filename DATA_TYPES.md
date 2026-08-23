# OSC Data Types and Home Assistant Mapping

This integration routes OSC addresses like `/light/kitchen` to Home Assistant entities like `light.kitchen`.

The **OSC argument type** matters:

- `int` and `float` are handled differently in some cases.
- Only the **first OSC argument** is used for service mapping.
- If no argument is sent, the integration toggles the entity.

## Core Type Rules

| OSC argument (first value) | Result |
|---|---|
| *(no argument)* | `homeassistant.toggle` |
| `bool` (`true` / `false`) | `homeassistant.turn_on` / `homeassistant.turn_off` |
| `int 0` | `turn_off` / pause / close (domain-specific) |
| `int 1` | `turn_on` for most domains (for `light`, this is a plain `turn_on`, not brightness 1%) |
| `float 0.0–1.0` | Normalized control value (scaled by domain) |
| `int/float > 1` | Absolute value (domain-specific) |
| `str "on" / "off" / "toggle"` | `turn_on` / `turn_off` / `toggle` |

## Domain-Specific Numeric Mapping

### `light.*`
- `<= 0` → `light.turn_off`
- `int 1` → `homeassistant.turn_on` (restore last brightness)
- `float 0.0–1.0` → `light.turn_on` with `brightness_pct` (`0.5` → `50%`)
- `> 1` → `light.turn_on` with raw `brightness` (`1–255`)

### `media_player.*`
- `<= 0` → `media_player.media_pause`
- `0.0–1.0` → `media_player.volume_set` with `volume_level`
- `> 1` → treated as percent (`0–100`) and converted to `volume_level`

### `cover.*`
- `<= 0` → `cover.close_cover`
- `0.0–1.0` → `cover.set_cover_position` (`0–100`)
- `> 1` → `cover.set_cover_position` absolute percent (`0–100`, clamped)

### `fan.*`
- `<= 0` → `fan.turn_off`
- `0.0–1.0` → `fan.set_percentage` (`0–100`)
- `> 1` → `fan.set_percentage` absolute percent (`0–100`, clamped)

### `input_number.*` / `number.*`
- non-normalized numeric values are sent as-is via `set_value`
- `float 0.0–1.0` → scaled to the entity's `min`/`max` when available
  - `0.0` maps to `min`, `1.0` maps to `max`
  - Example: min `10`, max `30`, incoming `0.25` → `15`
- if `min`/`max` cannot be read, normalized floats pass through as raw values (`0.0–1.0`)

### `climate.*`
- non-normalized numeric values are sent as-is via `set_temperature`
- `float 0.0–1.0` → scaled to entity `min_temp`/`max_temp` when available
  - `0.0` maps to `min_temp`, `1.0` maps to `max_temp`
  - Example: min `16`, max `28`, incoming `0.5` → `22`
- if `min_temp`/`max_temp` cannot be read, normalized floats pass through as raw values (`0.0–1.0`)

### Other domains
- `<= 0` → `homeassistant.turn_off`
- `> 0` → `homeassistant.turn_on`

## Avoiding "0–1 becomes 0%–1%" mistakes

If you want normalized slider behavior, send a **float** (`f`) in the `0.0–1.0` range.

- Good for sliders/faders: `0.0 ... 1.0` as float
- Good for buttons/toggles: bool or integer `0/1`
- For absolute values (like brightness `0–255`), send values above `1`

If your OSC tool lets you choose type tags, prefer explicit float type tags for continuous controls.
