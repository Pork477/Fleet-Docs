# Fleet Swords messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  no-permission: '&cYou do not have permission to use this!'
  must-hold-sword: '&cYou must be holding your Fleet Sword!'
  not-your-sword: '&cThis Fleet Sword belongs to another player.'
  receive-sword: '&6&l» You received a Fleet Sword!'
  receive-sword-from-admin: '&6&l» You received a Fleet Sword from an admin!'
  give-sword-to: '&aGave a Fleet Sword to &e{player}&a.'
  inventory-full: '&cInventory full! &7Extra drops fell on the ground.'
  config-reloaded: '&aFleet Swords configuration reloaded.'
  progress-reset: '&cYour Fleet Swords combat progress has been reset by an admin.'
  key-found: '&6&lKEY FOUND! &7Lucky mob reward!'
  money-found: '&a&lMONEY FOUND! &7Economy reward triggered!'
  spawner-found: '&5&lSPAWNER FOUND! &7Lucky mob reward!'
  auto-sell-actionbar: '&a&lAUTO-SELL &8• &a+{currency}'
  xp-actionbar: '&6» &e+{amount} &6XP{level-suffix}'
  xp-level-suffix: ' &8• &7Sword Lv &6{level}'
  upgrade-success: '&a{enchant} &aupgraded to Level &6{level}&a! &8(-{amount} {currency})'
  upgrade-too-expensive: '&cNeed &e{amount} {currency}&c. You have &e{available}&c.'
  upgrade-unknown: '&cUnknown enchantment.'
  currency-unavailable: '&cThe shared enchantment balance is currently unavailable.'
  balance-set: '&a{player} has &e{amount} {currency} &aavailable.'
  mob-locked: '&c{mob} &crequires Sword Lv &e{sword} &cand Combat Lv &e{level}&c.'
  mob-level-up: '&6&lMOB LEVEL UP &8• &f{mob} &7reached &eLevel {level}&7!'
```
