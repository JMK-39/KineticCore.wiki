**English** | [简体中文](配置中心与配置文件)

# Config Center and Config Files

### Find an addon in the shared F6 menu

Press F6 to open the shared configuration center. Switch between its two layouts, then type TextStudio and open the matching module directly from the results.

![Switching the F6 configuration layout, searching for TextStudio and opening its module settings](https://raw.githubusercontent.com/wiki/JMK-39/KineticCore/media/bilingual-editors/KineticCore/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/KineticCore/media/bilingual-editors/KineticCore/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/KineticCore/media/bilingual-editors/KineticCore/en.srt)

## F6 config center

Press **F6** in game to open the config center. Almost every setting can be changed there; hovering over an option shows its description.

- Client settings (HUDs, compact status effects, scrolling and so on) only affect your own client.
- Server settings (spawn, first-join rewards, gameplay tweaks and so on) are decided by the server; changing them on a multiplayer server requires operator permission.
- Options marked "takes effect after restart" need a game or server restart once saved.

## Config files

From **26.11.24**, Core-owned settings are in **`config/kineticcore/core/`**. The filenames below are relative to that directory. Updated add-ons keep their own settings in `config/kineticcore/<modid>/`; already organized directories such as `config/modrefinery/` stay where they are.

| File | Contents |
|---|---|
| `general_mechanics.toml` | Gameplay: PVP protection, entity fixer, always edible, farmland protection, fast cobweb breaking, worlds to the recycle bin, creative void immunity, recipe book removal, death XP, mob despawning, void damage |
| `spawn_location.toml` | Custom spawn, see [Custom Spawn](Custom-Spawn) |
| `player_first_join.toml` | First-join rewards, see [First-Join Rewards](First-Join-Rewards) |
| `world_initialization.toml` | World init commands, see [World Init Commands](World-Init-Commands) |
| `spawn_eggs.toml` | Throwable spawn eggs |
| `attribute_overrides.toml` | Attribute range limits, see [Gameplay Tweaks](Gameplay-Tweaks) |
| `network_limits.toml` | Network limits and timeout, see [Gameplay Tweaks](Gameplay-Tweaks) |
| `startup_features.toml` | Startup feature switches (see below) |
| `log_cleaner.toml` | Log cleaning and filtering |
| `mini_effects_client.toml` | Compact status effects |
| `super_flight_client.toml` | The remembered Superman-flight target speed |
| `fps_client.toml` / `tps_client.toml` | FPS and TPS/MSPT HUDs |
| `startup_screen_client.toml` | Startup time and logged-in account display |
| `ui_client.toml` | Mouse wheel scroll speed in Kinetic screens |
| `default_client_options.txt` | Defaults for new game option files (exported from the config center) |
| `item_creator_presets.json` | Potion and spawn-egg presets saved on this client |

## Upgrading from earlier config paths

The owning module migrates its legacy file before reading settings. A normal successful migration moves the existing file, so the old path disappears. Existing custom values are read from the moved file.

| Earlier path under `config/kineticcore/` | New path under `config/kineticcore/core/` |
|---|---|
| `general.toml` | `general_mechanics.toml` |
| `setspawn.toml` | `spawn_location.toml` |
| `player.toml` | `player_first_join.toml` |
| `world_init.toml` | `world_initialization.toml` |
| `spawnegg.toml` | `spawn_eggs.toml` |
| `attributes.toml` | `attribute_overrides.toml` |
| `network.toml` | `network_limits.toml` |
| `startup.toml` | `startup_screen_client.toml` |
| `defaultoptions.txt` | `default_client_options.txt` |

Other Core files listed above keep their basenames when moving into `core/`. Migration happens when the corresponding module loads; a disabled module may not have migrated its optional file yet.

If both old and new files exist, the **new file takes precedence** and the old one is retained with a warning. Compare the two before cleaning up: automatic migration does not merge conflicting settings or overwrite the destination. Directory migration preserves conflicting files too. A migration error is reported instead of silently replacing that file with defaults.

Shared data paths retain their ownership: `config/kineticcore/datapack/` and its `data/`, `resources/`, and `pack_order.toml` stay shared. A world's `datapacks/` also stays in that world. Move only paths documented for the owning module; do not move the entire shared folder into `core/`.

## Data pack and resource pack directories

Custom data loaded by KineticCore is under `config/kineticcore/datapack/`:

| Path | Contents |
|---|---|
| `data/` | Custom data packs; **Open core data packs** on the failure page opens this directory. |
| `resources/` | Custom client resources, such as translations and textures. |
| `pack_order.toml` | Data pack and resource pack loading order. |

A world's own data packs are in its `datapacks/` directory. When singleplayer loading fails, you can read the pack and file diagnosis, locate the file or archive, and temporarily retry without the identified faulty local packs. Leaving and reopening the world loads the original packs again. Dedicated servers report errors in their logs only. See [Data Pack Recovery](Data-Pack-Recovery).

## Startup feature switches

`startup_features.toml` (also F6 → Startup feature switches) turns whole features off; changes need a restart. Features that can be switched off include:

- Client/server flight and noclip control, crawling
- Custom world spawn, world management (recycle bin)
- Bee behaviour, size and rendering fixes, mob despawn tweaks
- Client/server recipe book removal
- Server TPS sampling, damage indicator particle removal, GPU resource cleanup
- Compact status effects, default client options, client screen and flow tweaks, reading items in containers
- Larger network protocol limits, attribute range extension

Modpack makers can switch off a KineticCore feature here when another mod already provides the same thing.

Numeric controls use short, fixed-width fields. List-edit buttons also keep a fixed width; long text scrolls within the control.
