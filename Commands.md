# Commands

All commands require **Operator permission level 2**.

## `/setweaver editor`

Opens the **Sets Manager GUI** — the main hub for creating, editing, and managing armor sets.

## `/setweaver set <player> <role> <year>`

Assigns a **role** and **level/year** to a player. This determines which scoped set bonuses apply to them.

**Examples:**
```
/setweaver set @s mage 3        → Assigns role "mage", level 3 to yourself
/setweaver set Steve warrior 1  → Assigns role "warrior", level 1 to Steve
```

> **Note:** Role and level data persists across death and re-login. It's stored as a player attachment (NBT).

## `/setweaver check <player>`

Displays the current **role** and **level** assigned to a player.

**Example:**
```
/setweaver check @s
→ [SetWeaver] Steve: Role = mage, Level = 3
```
