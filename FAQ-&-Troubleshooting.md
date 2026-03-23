# FAQ & Troubleshooting

## Frequently Asked Questions

### How do I give different armor sets different bonuses?

Use **item tags**. Each set definition is linked to a tag. For example:
- `c:armors/iron` → all iron armor
- `c:armors/diamond` → all diamond armor
- `setweaver:my_custom_tag` → your own grouping (see [[Custom Tags]])

### Can the same armor piece have multiple set bonuses?

Yes! If an armor piece matches multiple tags (e.g., `c:armors` and `minecraft:chest_armor`), all matching sets are registered. The player can **SHIFT + scroll** to view each set's bonuses in the tooltip.

### Do set bonuses stack between tiers?

**No.** Each part threshold (2Part, 3Part, 4Part) is a **complete, standalone** bonus. When you equip a 4th piece, the 4Part bonus **replaces** the 3Part bonus entirely. Design each tier as a full bonus. If a part is empty, the previous part bonus will be applied (1Part is defined, 2Part empty, 3Part empty, 4Part defined ==> if 3Part is equipped, 1Part bonus is applied)

### How do I make a bonus apply to all players?

Use the scope `ALL Roles / ALL Levels`. The set file is stored in `all_roles_all_levels/`.

### How do I remove a set?

In the Sets Manager, select the set and click the **Delete** (✕) icon that appears next to it. Or manually delete the JSON file from `config/setweaver/set_armor/`.

### My custom tag doesn't show up!

After creating a tag, you must run `/reload` in chat for Minecraft to load the new datapack.

### Changes I made in the editor aren't reflected!

Click **Reload** in the Sets Manager, or reconnect. Sets are synced to clients on login and on reload.

---

## Common Issues

### "Namespace required" validation error

Tags must include a namespace: `c:armors` not `armors`. Use the format `namespace:path`.

### Attributes show wrong values

Check the **operation type**:
- `addition` → flat value (e.g., `4.0` = +4)
- `multiply_base` → base percentage (e.g., `0.4` = +40%)
- `multiply_total` → total multiplier (e.g., `0.1` = +10%, displayed as ×1.1)

### Set bonus not activating

1. Check that the player's **role and level** match the set's scope (`/setweaver check @s`)
2. Check that the armor items are in the correct **tag**
3. Verify the set passes **Validation**
4. Ensure the set has at least the matching number of pieces equipped

### Tooltip shows "[SHIFT to view Set Bonus]" but nothing happens

Make sure you're holding SHIFT while hovering, not before. The tooltip updates live.

### Attribute packages not collapsing

Packages only collapse when **2 or more** attributes from the package are present in the same bonus tier. A single matching attribute is always shown directly.

---

## File Paths Quick Reference

| File | Path |
|---|---|
| Set definitions | `config/setweaver/set_armor/<role>/<level>/<file>.json` |
| Attribute packages | `config/setweaver/attribute_packages.json` |
| Custom tags | `<world>/datapacks/setweaver_custom/data/<ns>/tags/item/<name>.json` |
| Mod JAR | `mods/setweaver-<version>.jar` |
