# Fleet Spawner Stack messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  prefix: "&8[&aFleetSpawners&8] "
  no-permission: "&cYou do not have permission."
  player-not-found: "&cThat player is not online."
  invalid-type: "&cUnknown spawner type."
  invalid-amount: "&cAmount must be a positive number."
  give-success: "&aGave &e%amount%x %type% &aspawner(s) to &e%player%&a."
  received: "&aYou received &e%amount%x %type% &aspawner(s)."
  only-players: "&cOnly players can use that command."
  no-spawners-in-hand: "&cHold matching custom spawners first."
  stack-full: "&cThat spawner stack is already full."
  not-owner: "&cOnly the owner can modify this spawner."
  added: "&aAdded &e%amount% &aspawner(s)."
  removed: "&aRemoved &e%amount% &aspawner(s)."
```
