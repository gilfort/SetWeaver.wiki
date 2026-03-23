# Custom Tags

SetWeaver can create **custom item tags** directly from in-game, stored as a datapack in your world save.

## Why Custom Tags?

Minecraft and mods provide tags like `c:armors/iron`, but you may want to create your own groupings:
- A mixed tag with Chainmail + Iron armor
- A tag for a specific modded armor set
- A cross-mod grouping

## Creating a Custom Tag

1. Open the Sets Manager (`/setweaver editor`)
2. Click **Tags** to open the Tag Browser
3. Click **Create Tag** in the bottom bar
4. Fill in:
   - **Namespace** — defaults to `setweaver` (use your own for organization)
   - **Tag Name** — e.g., `heavy_armor` (lowercase, underscores)
5. Click **+ Item** to add armor items
   - Only wearable armor items are shown (ArmorItem instances)
   - Search by name or ID
6. Click **Save**
7. Run `/reload` in chat to activate the tag

## Editing Existing Tags

In the Tag Browser, select a `setweaver:`-namespaced tag and click **[Edit]** to modify it:
- Add or remove items
- Save overwrites the existing tag file

> **Note:** Only tags with the `setweaver` namespace (or any custom namespace you created through the mod) show the Edit button.

## File Structure

Tags are saved as a standard Minecraft datapack:

```
<world>/datapacks/setweaver_custom/
├── pack.mcmeta
└── data/
    └── <namespace>/
        └── tags/
            └── item/
                └── <tagname>.json
```

### Tag JSON Format

```json
{
  "replace": false,
  "values": [
    "minecraft:chainmail_helmet",
    "minecraft:chainmail_chestplate",
    "minecraft:chainmail_leggings",
    "minecraft:chainmail_boots",
    "minecraft:iron_helmet",
    "minecraft:iron_chestplate",
    "minecraft:iron_leggings",
    "minecraft:iron_boots"
  ]
}
```

- `"replace": false` means the tag **merges** with any existing tag of the same name
- After saving, always run `/reload` for Minecraft to pick up the new tag

## Using Custom Tags in Sets

Once the tag is active (after `/reload`), it appears in the Tag Browser and can be selected when creating a new set via the Set Wizard.
