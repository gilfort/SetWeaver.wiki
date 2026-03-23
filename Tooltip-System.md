# Tooltip System

SetWeaver adds dynamic tooltip information to any armor item that belongs to a registered set.

## Basic Display

When hovering over an armor piece, hold **SHIFT** to see set bonus information:

```
Iron Helmet
...
[SHIFT to view Set Bonus]
```

With SHIFT held:

```
Iron Helmet
...
[Set Bonus 2/4]         ← 2 pieces worn out of 4 possible
[Set: Iron Guardian]
  Resistance I
  +4 Armor
  +2 Armor Toughness
───────────────────
Equip 2 more piece(s) for next bonus
```

## Progress Indicator

- `[Set Bonus 2/4]` — Currently wearing 2 matching pieces, 4 is max
- Shows which threshold is active and how many more pieces are needed
- **Aqua** colored header

## Multiple Sets

When the same armor piece belongs to multiple sets (different scopes), a **pagination indicator** appears:

```
[Set Bonus 2/4]  ◄ 1/3 — Scroll ►
```

- Use **SHIFT + Mouse Scroll** to cycle through sets
- Page wraps around (last → first, first → last)

## Attribute Display Format

Attributes are shown with clear operation indicators:

| Operation | Display | Example |
|---|---|---|
| `addition` | `+{value} {name}` | `+4 Armor` |
| `multiply_base` | `+{%} {name} (base)` | `+40% Armor (base)` |
| `multiply_total` | `{name} ×{multiplier} (total)` | `Armor ×1.4 (total)` |

Percentage-based attributes (like Crit Chance from mods) automatically display as percentages:
- `+80% Crit Chance` instead of `+0.80 Crit Chance`

## Effect Display

Effects show in **dark purple** with their level:
```
  ◆ Speed II
  ◆ Fire Resistance I
```

## Attribute Packages

When [[Attribute Packages]] are configured, grouped attributes collapse:

**Collapsed (default):**
```
  Defense Increased [ALT]
```

**Expanded (hold ALT):**
```
  Defense:
    +4 Armor
    +2 Armor Toughness
    +0.5 Knockback Resistance
```

## Color Legend

| Color | Element |
|---|---|
| **Aqua** | Set bonus header `[Set Bonus X/Y]` |
| **Gold** | Set name `[Set: Name]` |
| **Green** | Attribute values |
| **Dark Green** | Modifier suffixes `(base)`, `(total)` |
| **Dark Purple** | Potion effects |
| **Yellow** | Package header (when expanded) |
| **Gray** | Hints, secondary text, `[ALT]`/`[SHIFT]` labels |
