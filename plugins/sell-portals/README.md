# Fleet Sell Portals

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Sell drops automatically in a collection area.

**Economy** · Listing 1.0.5 · Local descriptor 1.0.1 · [Version notes](../../VERSIONS.md)

## First test

Give one portal, place it above an isolated collection area and drop one priced item. Verify a single payment. Repeat with an unpriced item before connecting a farm.

The scan interval is 10 ticks. The default area extends 256 blocks below the portal. Check for other farms directly underneath.

## Commands

Aliases: sellportals, fsp

- `/sellportal give <player> [amount]`
- `/sellportal admin`
- `/sellportal reload`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetsellportals.admin` | `op` | Allows use of all FleetSellPortals admin commands and the admin panel. |
| `fleetsellportals.give` | `op` | Allows giving sell portal items. |
| `fleetsellportals.reload` | `op` | Allows reloading FleetSellPortals config. |
| `fleetsellportals.remove` | `op` | Allows removing placed sell portals. |
| `fleetsellportals.panel` | `op` | Allows opening the admin panel. |
| `fleetsellportals.bypass.limit` | `op` | Bypasses sell portal placement limits. |
| `fleetsellportals.bypass.skyblock` | `op` | Bypasses SkyBlock island placement checks. |
| `fleetsellportals.limit.1` | `false` | Allows placing up to 1 sell portal. |
| `fleetsellportals.limit.3` | `false` | Allows placing up to 3 sell portals. |
| `fleetsellportals.limit.5` | `false` | Allows placing up to 5 sell portals. |
| `fleetsellportals.limit.10` | `false` | Allows placing up to 10 sell portals. |

## Default files

Compare these bundled examples with `plugins/FleetSellPortals/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend:
  - Vault
  - SuperiorSkyblock2
  - BentoBox
  - IridiumSkyblock
  - IridiumSkyBlock
  - uSkyBlock
  - USkyBlock
  - ASkyBlock
authors:
  - Fleet
description: Sell portals that automatically sell dropped items through Vault.
commands:
  sellportal:
    description: FleetSellPortals admin command.
    usage: /sellportal <give|reload|admin> [player] [amount]
    aliases:
      - sellportals
      - fsp
permissions:
  fleetsellportals.admin:
    description: Allows use of all FleetSellPortals admin commands and the admin panel.
    default: op
  fleetsellportals.give:
    description: Allows giving sell portal items.
    default: op
  fleetsellportals.reload:
    description: Allows reloading FleetSellPortals config.
    default: op
  fleetsellportals.remove:
    description: Allows removing placed sell portals.
    default: op
  fleetsellportals.panel:
    description: Allows opening the admin panel.
    default: op
  fleetsellportals.bypass.limit:
    description: Bypasses sell portal placement limits.
    default: op
  fleetsellportals.bypass.skyblock:
    description: Bypasses SkyBlock island placement checks.
    default: op
  fleetsellportals.limit.1:
    description: Allows placing up to 1 sell portal.
    default: false
  fleetsellportals.limit.3:
    description: Allows placing up to 3 sell portals.
    default: false
  fleetsellportals.limit.5:
    description: Allows placing up to 5 sell portals.
    default: false
  fleetsellportals.limit.10:
    description: Allows placing up to 10 sell portals.
    default: false
```
