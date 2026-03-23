# Armor Set JSON Format

While the in-game editor handles file creation, understanding the JSON format is useful for bulk editing or automation.

## File Naming

```
{namespace}__{tagpath}.json
```

The tag `c:armors/iron` becomes the filename `c__armors__iron.json` (colons → `__`, slashes → `__`).

## File Location

```
config/setweaver/set_armor/<role>/<level>/<filename>.json
```

See [[Roles & Levels]] for directory structure details.

## Full Example

```json
{
  "displayName": "Iron Guardian",
  "parts": {
    "2Part": {
      "Effects": [
        {
          "Effect": "minecraft:resistance",
          "Amplifier": 0
        }
      ],
      "Attributes": [
        {
          "attribute": "minecraft:generic.armor",
          "value": 2.0,
          "modifier": "addition"
        }
      ]
    },
    "4Part": {
      "Effects": [
        {
          "Effect": "minecraft:resistance",
          "Amplifier": 1
        },
        {
          "Effect": "minecraft:fire_resistance",
          "Amplifier": 0
        }
      ],
      "Attributes": [
        {
          "attribute": "minecraft:generic.armor",
          "value": 4.0,
          "modifier": "addition"
        },
        {
          "attribute": "minecraft:generic.armor_toughness",
          "value": 0.2,
          "modifier": "multiply_base"
        }
      ]
    }
  }
}
```

## Field Reference

### Root Object

| Field | Type | Required | Description |
|---|---|---|---|
| `displayName` | String | Yes | Human-readable set name shown in tooltips |
| `parts` | Object | Yes | Part thresholds (`1Part`, `2Part`, `3Part`, `4Part`) |

### Part Threshold

| Field | Type | Description |
|---|---|---|
| `Effects` | Array | Potion effects applied when threshold is met |
| `Attributes` | Array | Attribute modifiers applied when threshold is met |

### Effect Entry

| Field | Type | Example | Description |
|---|---|---|---|
| `Effect` | String | `"minecraft:speed"` | Namespaced effect ID |
| `Amplifier` | Integer | `0` | Effect level (0 = I, 1 = II, ..., 9 = X) |

### Attribute Entry

| Field | Type | Example | Description |
|---|---|---|---|
| `attribute` | String | `"minecraft:generic.armor"` | Namespaced attribute ID |
| `value` | Double | `4.0` | Numeric value |
| `modifier` | String | `"addition"` | Operation type: `addition`, `multiply_base`, or `multiply_total` |

## Threshold Behavior

- Only the **highest matching threshold** is active (no stacking)
- With 3 pieces equipped and thresholds `2Part` and `4Part` defined: `2Part` is active
- Each threshold is a **complete** bonus definition — design them as standalone tiers
