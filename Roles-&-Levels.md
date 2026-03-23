# Roles & Levels

Roles and Levels allow you to **scope** set bonuses to specific player groups. This is ideal for RPG servers where different classes or progression tiers should receive different bonuses from the same armor.

## Concept

- **Role** — A string label (e.g., `mage`, `warrior`, `healer`)
- **Level** — An integer (e.g., `1`, `2`, `3`, representing progression tiers or years)

Each player can have **one role** and **one level** assigned at a time.

## Assigning Roles & Levels

```
/setweaver set <player> <role> <level>
/setweaver set @s mage 3
```

Data **persists across death and re-login** (stored as player NBT attachment).

## Scoping Sets

When creating a set, you choose its scope:

| Role | Level | Who it applies to |
|---|---|---|
| `ALL` | `ALL` | Every player |
| `ALL` | `3` | Every player at Level 3 |
| `mage` | `ALL` | All mages, any level |
| `mage` | `3` | Only Level 3 mages |

## Directory Structure

The scope determines where the set file is stored:

```
config/setweaver/set_armor/
├── all_roles_all_levels/           ← ALL roles, ALL levels
│   └── c__armors.json
├── all_roles/
│   └── 3/                          ← ALL roles, Level 3
│       └── c__armors__iron.json
├── mage/
│   └── all_levels/                 ← Role "mage", ALL levels
│       └── c__armors__iron.json
│   └── 3/                          ← Role "mage", Level 3
│       └── c__armors__iron.json
```

## Priority / Specificity

When multiple sets match the same tag for a player, the **most specific** scope wins:

1. **Role + Level** (most specific) — e.g., `mage/3/`
2. **ALL roles + Level** — e.g., `all_roles/3/`
3. **Role + ALL levels** — e.g., `mage/all_levels/`
4. **ALL roles + ALL levels** (least specific) — e.g., `all_roles_all_levels/`

> **Important:** Scopes do **not** merge. The winning scope's set replaces all less-specific ones for that tag.

## Example Scenario

A server with 3 classes and 5 progression tiers:

```
/setweaver set Alice warrior 1
/setweaver set Bob mage 3
/setweaver set Charlie healer 5
```

Set definitions:
- `all_roles_all_levels/c__armors__iron.json` — Base iron set bonus for everyone
- `warrior/1/c__armors__iron.json` — Special warrior-only iron bonus at Level 1
- `mage/3/c__armors__iron.json` — Mage-specific iron bonus at Level 3

**Alice** (warrior/1) gets the warrior-specific bonus.
**Bob** (mage/3) gets the mage-specific bonus.
**Charlie** (healer/5) gets the universal fallback (no healer/5 definition exists).
