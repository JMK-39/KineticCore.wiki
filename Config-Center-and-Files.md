**English** | [简体中文](配置中心与配置文件)

# Config Center and Config Files

## F6 config center

Press **F6** in game to open the config center. Almost every setting can be changed there; hovering over an option shows its description.

- Client settings (HUDs, compact status effects, scrolling and so on) only affect your own client.
- Server settings (spawn, first-join rewards, gameplay tweaks and so on) are decided by the server; changing them on a multiplayer server requires operator permission.
- Options marked "takes effect after restart" need a game or server restart once saved.

## Config files

All config files are in `config/kineticcore/`.

| File | Contents |
|---|---|
| `general.toml` | Gameplay: PVP protection, entity fixer, always edible, farmland protection, fast cobweb breaking, worlds to the recycle bin, creative void immunity, recipe book removal, death XP, mob despawning, void damage |
| `setspawn.toml` | Custom spawn, see [Custom Spawn](Custom-Spawn) |
| `player.toml` | First-join rewards, see [First-Join Rewards](First-Join-Rewards) |
| `world_init.toml` | World init commands, see [World Init Commands](World-Init-Commands) |
| `spawnegg.toml` | Throwable spawn eggs |
| `attributes.toml` | Attribute range limits, see [Gameplay Tweaks](Gameplay-Tweaks) |
| `network.toml` | Network limits and timeout, see [Gameplay Tweaks](Gameplay-Tweaks) |
| `startup_features.toml` | Startup feature switches (see below) |
| `log_cleaner.toml` | Log cleaning and filtering |
| `mini_effects_client.toml` | Compact status effects |
| `super_flight_client.toml` | The remembered Superman-flight target speed |
| `fps_client.toml` / `tps_client.toml` | FPS and TPS/MSPT HUDs |
| `startup.toml` | Startup time and logged-in account display |
| `ui_client.toml` | Mouse wheel scroll speed in Kinetic screens |
| `defaultoptions.txt` | Defaults for new game option files (exported from the config center) |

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
