# Fleet Island Mines

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Place and reset personal mines.

**Production** · Listing 1.0.4 · Local descriptor 1.0.0 · [Version notes](../../VERSIONS.md)

## First test

On a test island, give one size 3 mine and place it clear of buildings. Mine a block and watch one reset. Check the boundary before offering larger sizes.

Placement starts in SKYBLOCK_ONLY mode. Mine sizes run from 3 to 32 with a default limit of one per player.

## Commands

Aliases: —

- `/islandmine give <player> <size> [amount]`
- `/islandmine admin`
- `/islandmine reload`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `islandmines.admin` | `op` | Full Island Mines admin access. |
| `islandmines.admin.give` | `op` | Allows giving island mine items. |
| `islandmines.admin.menu` | `op` | Allows opening the admin mine browser. |
| `islandmines.admin.reload` | `op` | Allows reloading the plugin config. |
| `islandmines.place` | `true` | Allows placing island mine items when placement permission is required in config. |
| `islandmines.limit.bypass` | `op` | Bypasses the per-player island mine limit. |

## Default files

Compare these bundled examples with `plugins/FleetsIslandMines/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend:
  - Vault
  - BentoBox
  - BSkyBlock
  - AcidIsland
  - CaveBlock
  - AOneBlock
  - SkyGrid
  - Boxed
  - SuperiorSkyblock2
  - SuperiorSkyblock
  - IridiumSkyblock
  - ASkyBlock
  - uSkyBlock
  - FabledSkyBlock
  - FabledSkyblock
commands:
  islandmine:
    description: Gives and manages island mine items.
    usage: /islandmine give <player> <size> [amount] or /islandmine admin or /islandmine reload
permissions:
  islandmines.admin:
    description: Full Island Mines admin access.
    default: op
    children:
      islandmines.admin.give: true
      islandmines.admin.menu: true
      islandmines.admin.reload: true
      islandmines.place: true
      islandmines.limit.bypass: true
  islandmines.admin.give:
    description: Allows giving island mine items.
    default: op
  islandmines.admin.menu:
    description: Allows opening the admin mine browser.
    default: op
  islandmines.admin.reload:
    description: Allows reloading the plugin config.
    default: op
  islandmines.place:
    description: Allows placing island mine items when placement permission is required in config.
    default: true
  islandmines.limit.bypass:
    description: Bypasses the per-player island mine limit.
    default: op
```
