**English** | [简体中文](首次进入奖励)

# First-Join Rewards

Gives items and equipment and runs commands when a new player joins a world for the first time. The settings are in `config/kineticcore/core/player_first_join.toml` and can also be edited in F6.

## Who gets them

Both conditions must hold:

1. The player does not have the "received" mark;
2. The player has played this world for no more than 1 minute.

So testing in an old world you have already played in gives nothing; create a new world to test.

## What happens

1. Wait `delay_ticks` (20 ticks by default).
2. If `clear_inventory = true`, clear the 9 hotbar slots (inventory and equipment are kept).
3. Put `items` into their slots, put `armor` into its slots, then run `commands`.
4. The "received" mark is set **only once everything was granted**.

If an item in the config is wrong and fails to parse, nothing is cleared, granted or marked this time, and the log shows `[FirstJoin] 物品解析失败` (item parse failed). After fixing the config, the player still gets the rewards when rejoining within the first minute of play.

Starting with KineticCore 26.11.26, rewards are parsed using the registries of the world that grants them. If you use a data pack enchantment in the reward config, load that data pack in each world that grants the reward. On NeoForge 1.21.1 and 26.1.2, you can return to the title screen and try the same reward in another new world within the same Minecraft session.

## Example

```toml
[first_join]
enable = true
clear_inventory = true
delay_ticks = 20
items = ["[0] 1x minecraft:iron_sword", "[1] 32x minecraft:bread", "[2] 16x minecraft:apple"]
commands = ["say Welcome @s!"]

[first_join.armor]
helmet = "1x minecraft:leather_helmet[enchantments={\"minecraft:protection\":2}]"
offhand = "1x minecraft:shield"
```

- An `items` entry is `[slot] countx itemID`; slots 0–8 are the hotbar. Without a slot, items fill slots in order.
- Item data is written differently on each Minecraft version, see [Item Text Syntax](Item-Text-Syntax). The armor above uses the 26.1.2 syntax.
- `@s` and `@player` in `commands` are replaced with the player's name; commands need no `/`.

## Building the config from in-game items

An operator puts the items and equipment to hand out into their own inventory and equipment slots and runs `/kt setfirstjoin`. The current inventory, equipment and offhand are written to the config in the correct syntax for that version.
