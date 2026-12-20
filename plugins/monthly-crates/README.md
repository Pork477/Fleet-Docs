# Fleet Monthly Crates

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Run animated reward draws with a configurable prize pool.

**Events** · Listing 1.0 · Local descriptor 1.0-SNAPSHOT · [Version notes](../../VERSIONS.md)

## First test

Use /mcrate admin to review the monthly pool. Run /mcrate get monthly 1 and place the crate in an open space. Check the final reward and inventory.

Wheel height starts at 1.20 blocks. Edit prize pools through the admin menu. Back up generated crates.yml before changing rewards.

## Commands

Aliases: mcrate, mcra

- `/monthlycrate help`
- `/monthlycrate admin`
- `/monthlycrate get [crate] [amount]`
- `/monthlycrate give <player> [crate] [amount]`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetmonthly.open` | `true` | Open a crate |
| `fleetmonthly.admin` | `op` | Manage the plugin |
| `fleetmonthly.get` | `op` | Claim a crate |
| `fleetmonthly.give` | `op` | Give a crate |

## Default files

Compare these bundled examples with `plugins/FleetMonthly/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend: [Vault, LuckPerms, PermissionsEx, GroupManager]
commands:
  monthlycrate:
    aliases: [mcrate, mcra]
    description: Manage and open monthly crates
permissions:
  fleetmonthly.open:
    default: true
  fleetmonthly.admin:
    default: op
    children:
      fleetmonthly.get: true
      fleetmonthly.give: true
  fleetmonthly.get:
    default: op
  fleetmonthly.give:
    default: op
```
