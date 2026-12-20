# Fleet Pets

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Collect companions, hatch eggs and equip perks.

**Companions** · Listing 1.0 · Local descriptor 1.6.2 · [Version notes](../../VERSIONS.md)

## First test

Use /pets admin list to find a valid ID. Give one pet, open /pets as the recipient and equip it. Compare a single reward before and after equipping.

Storage starts at 27 and equip slots at 5. Check the egg pool and pet ID if a hatch yields the wrong companion.

## Commands

Aliases: —

- `/pets`
- `/pets admin`
- `/pets admin list`
- `/pets admin give <player> <pet>`
- `/pets admin egg <player> <egg> [1-16]`
- `/pets admin reload`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetpets.admin` | `op` | Manage the plugin |
| `fleetpets.use` | `true` | Use player features |
| `fleetpets.storage.<number>` | Override | Raise collection capacity |
| `fleetpets.equip.<number>` | Override | Set companion slots |

## Default files

Compare these bundled examples with `plugins/FleetPets/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)
- [eggs.yml](defaults/eggs.yml)
- [gui.yml](defaults/gui.yml)
- [integrations.yml](defaults/integrations.yml)
- [messages.yml](defaults/messages.yml)
- [pets/geode-golem.yml](defaults/pets/geode-golem.yml)
- [pets/harvest-sprite.yml](defaults/pets/harvest-sprite.yml)
- [pets/void-wisp.yml](defaults/pets/void-wisp.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend: [Vault, PlaceholderAPI, LuckPerms, FleetSellPortals, FleetsIslandMines, HarvesterHoe, FleetGenerators, BentoBox, TokenEnchant, Factions, SuperiorSkyblock2, uSkyBlock, ASkyBlock]
commands:
  pets:
    description: Open your pet collection
    usage: /pets
permissions:
  fleetpets.admin:
    default: op
  fleetpets.use:
    default: true
```
