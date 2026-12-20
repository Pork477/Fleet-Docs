# Fleet Spawner Stack

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Combine spawners and nearby mobs into stacks.

**Production** · Listing 1.0.4 · Local descriptor 1.0.1-compat · [Version notes](../../VERSIONS.md)

## First test

Give two matching spawners and place them near each other. Read the stack count, then compare it with a second pair outside the configured radius.

Spawner stacks start with radius 5 and a cap of 256. Mob stacking has its own radius of 6 and cap of 250. Tune them separately.

## Commands

Aliases: fs, spawnerstacker

- `/fleetspawners give <player> <type> [amount]`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetspawners.admin` | `op` | Allows FleetSpawners admin commands. |

## Default files

Compare these bundled examples with `plugins/FleetSpawners/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
commands:
  fleetspawners:
    description: FleetSpawners admin command.
    usage: /fleetspawners give <player> <type> [amount]
    aliases: [fs, spawnerstacker]
permissions:
  fleetspawners.admin:
    description: Allows FleetSpawners admin commands.
    default: op
```
