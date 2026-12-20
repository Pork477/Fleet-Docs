# Fleet Harvester Hoes

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Turn crop harvesting into tool upgrades.

**Progression** · Listing 1.0.5 · Local descriptor 1.0.0 · [Version notes](../../VERSIONS.md)

## First test

Create a small farm zone with /harvester zone create demo and follow the selection prompts. Give a test player a hoe. Harvest a mature crop inside and outside the zone, then compare stats.

settings.require-zone is true. Check the zone before changing rewards. The default regrow delay is 3,500 ms.

## Commands

Aliases: —

- `/harvester help`
- `/harvester stats [player]`
- `/harvester level [player]`
- `/harvester give <player>`
- `/harvester admin`
- `/harvester reload`
- `/harvester wand`
- `/harvester zone create <name>`
- `/harvester zone list`
- `/harvester zone gui`
- `/harvester npc list`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `harvesterhoe.use` | `true` | Allows using the Fleet Harvester Hoe |
| `harvesterhoe.admin` | `op` | Allows admin commands (give, zone management, npc management, reload, wand) |

## Default files

Compare these bundled examples with `plugins/HarvesterHoe/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend:
  - PlaceholderAPI
  - Vault

commands:
  harvester:
    description: Fleet Harvester Hoes — main command
    usage: /harvester help
    permission: harvesterhoe.use

permissions:
  harvesterhoe.use:
    description: Allows using the Fleet Harvester Hoe
    default: true
  harvesterhoe.admin:
    description: Allows admin commands (give, zone management, npc management, reload, wand)
    default: op
```
