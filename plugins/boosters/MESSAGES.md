# Fleet Boosters messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  prefix: "&b&lFleetBoosters &8> &7"
  no-permission: "&cYou do not have permission."
  reloaded: "&aFleetBoosters reloaded."
  player-only: "&cOnly players can use this command."
  activation-confirm-required: "&eConfirm this booster before activating it."
  booster-activated: "&7Activated &f%booster%&7."
  booster-received: "&7You received &bx%amount% &f%booster%&7."
  admin-action-logged: "&7Action logged to &flogs.yml&7."
  global-booster-start:
    - ""
    - "&b&lFleetBoosters &8> &f{activator} &ahas started a &c&l{multiplier_percent} {booster_name}&a!"
    - "&f| &7Audience: &bGLOBAL &8| &7Ends in: &f{duration}"
  team-booster-start:
    - "&b&lFleetBoosters &8> &f{activator} &ahas started a &c{multiplier_percent} {booster_name} &7for your team."
    - "&f| &7Ends in: &b{duration}"
  personal-booster-start:
    - "&b&lFleetBoosters &8> &aYour &c{multiplier_percent} {booster_name} &ais now active."
    - "&f| &7Ends in: &b{duration}"
  thank-button: "&b&l[CLICK TO THANK] &7Thank &f{activator} &7and receive &a${amount}&7."
  thank-hover: "&bClick to thank {activator} for boosting the server."
  thank-received: "&b&lFleetBoosters &8> &7You thanked &f{activator} &7and received &a${amount}&7."
  thank-owner: "&b&lFleetBoosters &8> &f{player} &7thanked you for running a &bglobal booster&7."
  thank-unavailable: "&b&lFleetBoosters &8> &cThat booster cannot be thanked."
  join-active: "&b&lFleetBoosters &8> &aThere are &f{count} &aactive boosters affecting you."
  offline-booster-header: "&b&lFleetBoosters &8> &7Offline booster update:"
  offline-booster-active: "&f| &a{booster} &7has &b{remaining} &7left."
  offline-booster-expired: "&f| &c{booster} &7ended while you were offline."
```
