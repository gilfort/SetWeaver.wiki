# Set Editor — Creating & Editing Sets

## Sets Manager (Main Screen)

Open with `/setweaver editor`. This is the central hub.

### Layout

| Panel | Content |
|---|---|
| **Left** | Scrollable list of all loaded sets, grouped by category. Sets without applicable effects/attributes appear under "Not Active". |
| **Right** | Detail view of the selected set (tag, scope, part thresholds with effects & attributes) |

### Bottom Buttons

| Button | Action |
|---|---|
| **Reload** | Reloads all set definitions from disk and syncs to all players |
| **Validate** | Runs validation checks on all set files (see [[Validation]]) |
| **Tags** | Opens the Tag Browser — lists all tags containing armor items |
| **Packages** | Opens the [[Attribute Packages]] editor |
| **Create** | Starts the Set Wizard to create a new set |
| **Close** | Closes the GUI |

### Inline Set Actions

When a set is selected, action icons appear next to it:

| Icon | Action |
|---|---|
| **Edit** (pencil) | Opens the Set Editor for the selected set |
| **Copy** | Creates a duplicate with a new name via the Wizard |
| **Delete** (✕) | Removes the set file |

---

## Set Wizard (Step 1)

The Wizard guides you through defining the set's identity:

1. **Tag** — Select an existing item tag or type a custom one (e.g., `c:armors/iron`)
   - Tags determine which armor pieces belong to this set
   - Only tags containing armor items are shown
2. **Role Scope** — `ALL` (applies to everyone) or a specific role name
3. **Level Scope** — `ALL` or a specific level number
4. **Display Name** — Shown in tooltips (e.g., "Iron Guardian")

> **Rule:** If you choose a specific role, you must also choose a specific level (or ALL for both).

---

## Set Editor (Step 2)

After the Wizard, or when editing an existing set:

### Part Thresholds

Each set has 4 possible thresholds: **1 Part**, **2 Part**, **3 Part**, **4 Part**.

- **Toggle** each threshold on/off
- The system applies the **highest threshold** that the player meets
  - Example: With 3 pieces equipped and thresholds at 2 and 4 → the 2 Part bonus is active
- Thresholds are **independent** — the 4 Part bonus replaces the 2 Part bonus entirely (no stacking)

### Adding Effects

Click **+ Effect** on a part threshold to add a potion effect:
1. Select the effect from a searchable list (all registered effects, including modded)
2. Set the **amplifier** (0 = Level I, 1 = Level II, ..., 9 = Level X)

### Adding Attributes

Click **+ Attribute** on a part threshold to add an attribute modifier:
1. Select the attribute from a searchable list
2. Choose the **operation**:
   - `addition` — Flat value added (e.g., `+4 Armor`)
   - `multiply_base` — Percentage of base value (e.g., `+40% Armor (base)`)
   - `multiply_total` — Multiplier on final value (e.g., `Armor ×1.4 (total)`)
3. Enter the **value**

### Attribute Operations Explained

| Operation | Value `0.4` on Armor | Tooltip Display | How It Works |
|---|---|---|---|
| `addition` | +0.4 flat armor | `+0.4 Armor` | Added directly to base |
| `multiply_base` | +40% of base | `+40% Armor (base)` | Multiplies base value, applied before total |
| `multiply_total` | ×1.4 final | `Armor ×1.4 (total)` | Multiplies the entire final value |

### Preview

The editor shows a live preview of each part's bonuses with human-readable attribute formatting (respecting percentage-based attributes like Crit Chance).

### Save

Click **Save** to write the JSON file and sync to all connected players immediately.
