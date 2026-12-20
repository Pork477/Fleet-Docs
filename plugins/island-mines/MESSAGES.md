# Fleet Island Mines messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  # Placeholders:
  # {label} command label, {player} player name, {size} mine size, {amount} item amount,
  # {min}/{max} size limits, {ore} ore level name, {cost} formatted upgrade cost.
  no-permission: "&cYou do not have permission to do that."
  players-only: "&cOnly players can use that command."
  command-usage: "&eUsage: /{label} give <player> <size> [amount], /{label} admin, or /{label} reload"
  config-reloaded: "&aFleetsIslandMines config reloaded."
  player-not-online: "&cThat player is not online."
  invalid-size: "&cSize must be between {min} and {max}."
  mine-given: "&aGave {amount} island mine(s) sized {size} to {player}."
  mine-received: "&aYou received an Island Mine sized {size}."
  mine-created: "&aIsland mine created. Size: {size}."
  mine-reset: "&aMine reset."
  mine-auto-reset: "&bYour island mine has reset."
  ore-upgraded: "&aOre upgraded to {ore}."
  max-level: "&eThis mine is already at max ore level."
  not-enough-money: "&cYou need {cost} to upgrade this mine."
  upgrades-unavailable: "&cUpgrades are currently unavailable."
  upgrade-no-permission: "&cYou cannot unlock that ore level."
  payment-failed: "&cThe upgrade payment could not be completed."
  mine-limit-reached: "&cYou already have the maximum amount of island mines."
  mine-deleted: "&aIsland mine deleted and returned to your inventory."
  admin-mine-deleted: "&cIsland mine deleted by an admin."
  mine-deleted-island-removed: "&eYour island mine was deleted because the island was removed. The mine item was returned to you."
  invalid-mine-item: "&cThat island mine item is no longer valid."
  not-allowed-mine: "&cYou are not allowed to mine here."
  not-allowed-manage: "&cOnly the island mine owner can manage this mine."
  trusted-added: "&aAdded {player} to this mine."
  trusted-removed: "&eRemoved {player} from this mine."
  shell-break-blocked: "&cUse the island mine menu to delete this mine."
  no-room: "&cThere is not enough room above this spot for that mine size."
  overlaps: "&cThis island mine would overlap another island mine."
  area-obstructed: "&cThat area is obstructed. Clear the space before placing an island mine."
  not-on-skyblock-island: "&cYou can only place island mines on a skyblock island."
  not-skyblock-member: "&cYou can only place island mines on an island you own or are a member of."
  no-skyblock-hook: "&cIsland mines can only be placed on skyblock islands, but no supported skyblock plugin was found."
```
