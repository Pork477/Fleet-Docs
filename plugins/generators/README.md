# Fleet Generators

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Produce rewards from placeable blocks.

**Production** · Listing 1.0.5 · Local descriptor 1.1.1-compat · [Version notes](../../VERSIONS.md)

## First test

Run /fleetgenerators list, choose an existing ID and give one level 1 generator to a tester. Place it, wait one interval and collect once. Compare inventory and balance.

The pending reward cap is 2,304. Placement and break permission checks are enabled. Check reward commands against installed providers.

## Commands

Aliases: fgens, generators

- `/fleetgenerators list`
- `/fleetgenerators give <player> <generator-id> [level] [amount]`
- `/fleetgenerators reload`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetgenerators.admin` | `op` | Allows use of FleetGenerators admin commands. |
| `fleetgenerators.place` | `true` | Allows placing generator items. |
| `fleetgenerators.break` | `op` | Allows breaking generators. |

## Default files

Compare these bundled examples with `plugins/FleetGenerators/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend: [Vault, SuperiorSkyblock2, BentoBox, IridiumSkyblock, ASkyBlock, uSkyBlock, FabledSkyBlock]

commands:
  fleetgenerators:
    description: Main FleetGenerators admin command.
    aliases: [fgens, generators]
    usage: /fleetgenerators <give|reload|list>
    permission: fleetgenerators.admin

permissions:
  fleetgenerators.admin:
    description: Allows use of FleetGenerators admin commands.
    default: op
  fleetgenerators.place:
    description: Allows placing generator items.
    default: true
  fleetgenerators.break:
    description: Allows breaking generators.
    default: op
```
