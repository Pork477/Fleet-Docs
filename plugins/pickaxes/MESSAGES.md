# Fleet Pickaxes messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  no-permission: '&cYou do not have permission to use this!'
  must-hold-pickaxe: '&cYou must be holding your Fleet Pickaxe!'
  receive-pickaxe: '&6&l⛏ You received a Fleet Pickaxe!'
  receive-pickaxe-from-admin: '&6&l⛏ You received a Fleet Pickaxe from an admin!'
  give-pickaxe-to: '&aGave a Fleet Pickaxe to &e{player}&a.'
  inventory-full: '&c&lInventory full! &cSome drops fell on the ground.'
  config-reloaded: '&aFleet Pickaxes config reloaded.'
  progress-reset: '&cYour Fleet Pickaxes mining progress has been reset by an admin.'
  air-strike-fired: '&c&lAIR STRIKE! &7Radius {radius} cleared!'
  trench-fired: '&b&lTRENCH! &78×8 mining trench triggered!'
  bountiful-fired: '&6&lBOUNTIFUL! &7Double drops this swing!'
  tnt-fired: '&c&lTNT! &7Nearby ores caught in the blast!'
  transmute-fired: '&d&lTRANSMUTE! &7Upgraded &f{amount}&7 drop stack(s).'
  key-found: '&6&lKEY FOUND! &7Lucky mining reward!'
  money-found: '&a&lMONEY FOUND! &7Economy reward triggered!'
  spawner-found: '&5&lSPAWNER FOUND! &7Lucky mining reward!'
  auto-sell-actionbar: '&a&lAUTO-SELL &8» &a+{currency}'
  xp-actionbar: '&6⛏ &e+{amount} &6XP{level-suffix}'
  xp-level-suffix: ' &8» &7Pickaxe Lv &6{level}'
  upgrade-success: '&a{enchant} &aupgraded to Level &6{level}&a! &8(-{amount} {currency})'
  upgrade-too-expensive: '&cNeed &e{amount} {currency}&c. You have &e{available}&c.'
  upgrade-unknown: '&cUnknown enchantment.'
  currency-unavailable: '&cThe shared enchantment balance is currently unavailable.'
  balance-set: '&a{player} has &e{amount} {currency} &aavailable.'
```
