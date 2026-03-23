# Attribute Packages

Attribute Packages let you **group related attributes** into a single collapsed line in armor set tooltips, keeping the tooltip clean.

## How It Works

Without packages, a "Defense" bonus might show:
```
  +4 Armor
  +2 Armor Toughness
  +0.5 Knockback Resistance
```

With a "Defense" package, it collapses to:
```
  Defense Increased [ALT]
```

Hold **ALT** to expand:
```
  Defense:
    +4 Armor
    +2 Armor Toughness
    +0.5 Knockback Resistance
```

## Rules

- A package only collapses if **2 or more** of its attributes are present in a bonus tier
- If only **1** attribute from a package is present, it's shown directly (no collapsing)
- An attribute can belong to **multiple packages** — the one with the **lowest priority value** wins

## In-Game Editor

Open the Sets Manager (`/setweaver editor`) → click **Packages** in the bottom bar.

### Package Editor Features

| Action | Description |
|---|---|
| **+ Package** | Create a new package |
| **+ Attribute** | Add an attribute to the selected package (searchable list) |
| **Toggle** (●/○) | Enable/disable a package |
| **Delete** (✕) | Remove a package or individual attribute |
| **Name** | Editable text field |
| **Priority** | Lower number = higher priority (0 is highest) |
| **Save** | Writes to config and reloads |

## Priority System

When an attribute belongs to multiple packages:

| Package | Priority | Attributes in Bonus |
|---|---|---|
| "Defense" | 10 | Armor ✓, Armor Toughness ✓ → **2 matches → wins** |
| "Tank Stats" | 50 | Armor ✓, Max Health ✗ → 1 match → not enough |

The "Defense" package wins because:
1. It has ≥2 matching attributes in the bonus tier
2. It has a lower priority number (10 < 50)

## Config File

**Location:** `config/setweaver/attribute_packages.json`

```json
{
  "packages": [
    {
      "name": "Defense",
      "enabled": true,
      "priority": 10,
      "attributes": [
        "minecraft:generic.armor",
        "minecraft:generic.armor_toughness",
        "minecraft:generic.knockback_resistance"
      ]
    },
    {
      "name": "Offense",
      "enabled": true,
      "priority": 20,
      "attributes": [
        "minecraft:generic.attack_damage",
        "minecraft:generic.attack_speed"
      ]
    }
  ]
}
```

### Config Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | String | — | Display name in tooltips |
| `enabled` | Boolean | `true` | Whether this package is active |
| `priority` | Integer | `100` | Lower = higher priority for conflict resolution |
| `attributes` | String[] | — | List of namespaced attribute IDs |

> The config ships with a disabled "Defense" example. Enable it or create your own via the in-game editor.
