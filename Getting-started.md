# Getting Started

## Installation

1. Install NeoForge for Minecraft 1.21+
2. Place the SetWeaver `.jar` into your `mods/` folder (server **and** client)
3. Start the server — SetWeaver creates its config folder automatically

## First Launch

On first start, the following directory structure is created:

```
config/
└── setweaver/
    ├── set_armor/              ← Armor set definitions
    │   └── all_roles_all_levels/   ← Default scope (applies to everyone)
    └── attribute_packages.json ← Attribute grouping config
```

## Your First Set

1. Run `/setweaver editor` to open the Sets Manager
2. Click **Create** to start the Set Wizard
3. **Step 1 — Wizard:**
   - Select a tag (e.g., `c:armors/iron` for all iron armor)
   - Choose scope (Role/Level or "ALL")
   - Enter a display name
4. **Step 2 — Editor:**
   - Enable the part thresholds you want (2 Part, 3 Part, 4 Part)
   - Add effects (e.g., Speed I) and/or attributes (e.g., +4 Max Health)
   - Click **Save**
5. The set is now active. Equip the matching armor to see it work!

## File Locations

| Path | Purpose |
|---|---|
| `config/setweaver/set_armor/` | All armor set definition files |
| `config/setweaver/attribute_packages.json` | Attribute package grouping |
| `<world>/datapacks/setweaver_custom/` | Custom tags created in-game |
