# Fleet Player Shops

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Let players stock shops and trade with other players.

**Economy** · Listing 1.0.4 · Local descriptor 1.0.1 · [Version notes](../../VERSIONS.md)

## First test

Install Vault and an economy provider. Give one shop, stock it and buy a single item from another account. Check both balances, stock and the purchased item.

The starting price is 1.00. Keep exactly three trade button amounts. Empty a shop before breaking or deleting it.

## Commands

Aliases: fpshop, pshopadmin

- `/playershop give [player] [amount]`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetplayershops.admin` | `op` | Allows giving blank player shop blocks. |

## Default files

Compare these bundled examples with `plugins/FleetPlayerShops/` from your installed build. [Message reference](MESSAGES.md)

- [config.yml](defaults/config.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
depend: [Vault]
softdepend: [ExecutableItems, SCore, ItemsAdder, Oraxen, MMOItems, MythicMobs]
authors: [Fleet]
description: Player buy and sell shops backed by Vault economy.

commands:
  playershop:
    description: FleetPlayerShops admin command.
    usage: /playershop give [player] [amount]
    aliases: [fpshop, pshopadmin]
    permission: fleetplayershops.admin

permissions:
  fleetplayershops.admin:
    description: Allows giving blank player shop blocks.
    default: op
```
