# Fleet Generators messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  prefix: "&6&lFleetGenerators &8> &r"
  reloaded: "&aConfiguration reloaded."
  unknown-type: "&cUnknown generator type: &f{type}"
  give-usage: "&cUsage: /fleetgenerators give <player> <generator> [level] [amount]"
  given: "&aGave &f{amount}x &r{display} &7(Level {level}) &ato &f{player}&a."
  placed: "&aPlaced a &r{display}&a."
  no-permission-place: "&cYou do not have permission to place generators."
  no-permission-break: "&cYou do not have permission to break generators."
  withdrawn: "&aCollected &f{amount} {reward}&a."
  nothing-to-withdraw: "&cThis generator has nothing stored yet."
  upgraded: "&aUpgraded this generator to level &f{level} &afor &f${cost}&a."
  max-level: "&cThis generator is already max level."
  full: "&cThis generator is full. Collect rewards to resume generation."
  area-not-empty: "&cThere is not enough empty space to place that generator."
  skyblock-only-islands: "&cYou can only place generators on your SkyBlock island."
  skyblock-not-member: "&cYou can only place generators on islands you own or are a member of."
  not-generator-owner: "&cOnly the owner of this generator can open it."
  island-deleted-return: "&eSince your island was deleted, you got back &f{amount} &egenerator(s)."
  economy-missing: "&cVault economy was not found, so upgrades cannot charge money."
  not-enough-money: "&cYou need &f${cost} &cto upgrade this generator."
  upgrade-failed: "&cThe upgrade payment failed. Try again."
```
