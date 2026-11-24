**English** | [简体中文](世界初始化指令)

# World Init Commands

Runs a list of commands the **first time a world is loaded**, for example to set game rules or the time in a modpack. Loading the world again does not run them again.

The settings are in `config/kineticcore/core/world_initialization.toml`:

```toml
[world_init]
enable = true
commands = ["gamerule keepInventory true", "time set day", "say World Initialized!"]
```

- Each entry is one command, without `/` (a leading `/` is removed).
- Commands run with server permission.
