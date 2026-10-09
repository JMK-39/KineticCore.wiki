# Data Pack Loading Recovery

[简体中文](数据包加载防护) · [Home](Home)

KineticCore helps diagnose data pack errors when opening a singleplayer world on Forge 1.20.1, NeoForge 1.21.1 and NeoForge 26.1.2. The failure page replaces the vanilla Safe Mode action with a temporary retry that preserves the other enabled packs.

## Read the diagnosis

Select a row to see the pack, resource file and underlying error. Scroll the details panel if the message is long. Errors may include malformed JSON, invalid fields, or missing references to biomes, structures, configured features and template pools.

The file belongs to the pack that actually supplied the failed resource, including when one pack overrides another. A referenced namespace does not necessarily identify the faulty pack. When the source cannot be determined, the page says so instead of guessing a file.

## Locate and repair

- **Locate error file** selects the file in Windows Explorer. For a ZIP pack, it selects the archive; the details show the resource path inside the archive.
- **Open core data packs** opens `config/kineticcore/datapack/data`.
- **Open world data packs** opens the current world's `datapacks` directory.

Correct the resource or its missing dependency, then open the world again. Some missing tags are allowed by Minecraft as empty sets; these do not produce a fatal loading page merely because the tag is absent.

## Temporarily retry

**Temporarily skip and retry** excludes the faulty local packs identified by the current diagnosis, then retries normal world loading. Unrelated packs remain enabled. If another error becomes visible, the next page shows it and allows another temporary retry where possible.

The pack files are not changed, and the world's enabled/disabled pack choices are preserved. The next time you open the world, the original packs are loaded again. Repair the error to stop it recurring.

The retry action is disabled when no new faulty local pack can be identified. Built-in resources and mod JARs are not automatically disabled. Use the diagnosis to correct the relevant pack or mod dependency instead.

Skipping world-generation packs can leave dimensions, biomes or other resources unavailable. Keep a backup of the world and repair its required data before relying on a temporary load for normal play.

**Back** or Esc cancels loading and releases the world so it can be opened again.

## Dedicated servers

Dedicated servers write the pack, file and cause to their logs where the source can be determined. They do not open this page, launch Explorer, or automatically skip packs. Fix the reported files or dependencies before restarting the server.
