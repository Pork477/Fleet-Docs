# Fleet Harvester Hoes messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:

  # Item / general
  no-permission: "§cYou don't have permission to use this!"
  must-hold-hoe: "§cYou must be holding your Fleet Harvester Hoe!"
  need-hoe-to-harvest: "§c✗ You need a §6Fleet Harvester Hoe §cto harvest these crops!"
  receive-hoe: "§6§l✔ You received a Fleet Harvester Hoe!"
  receive-hoe-from-admin: "§6§l✔ You received a Fleet Harvester Hoe from an admin!"
  give-hoe-to: "§aGave a Fleet Harvester Hoe to §e{player}§a."
  no-crops-in-range: "§7No fully-grown crops in range."
  inventory-full: "§c⚠ §lInventory full! §cSome crops dropped on the ground."
  config-reloaded: "§a✔ Fleet Harvester Hoes config reloaded."
  progress-reset: "§c§lYour Fleet Harvester Hoes progress has been reset by an admin."

  # Enchant trigger announcements
  air-strike-fired: "§c§l⚡ AIR STRIKE! §7Radius {radius} cleared!"
  trench-fired: "§b§l⛏ TRENCH! §78×8 area harvest triggered!"
  bountiful-fired: "§6§l✦ BOUNTIFUL! §7Double drops this harvest!"
  tnt-fired: "§c§l💣 TNT! §7A crop bomb has been placed!"
  transmute-fired: "§d§l⚗ TRANSMUTE! §7Upgraded §f{amount}§7 drop(s) to a higher-tier crop!"
  key-found: "§6§l🔑 KEY FOUND! §7Lucky harvest!"
  money-found: "§a§l💰 MONEY FOUND! §7Eco reward triggered!"
  spawner-found: "§5§l✦ SPAWNER FOUND! §7Lucky harvest!"

  # Auto-sell action bar
  auto-sell-actionbar: "§a§l✦ AUTO-SELL §8» §a+{currency}"

  # Action bar XP
  xp-actionbar: "§6⚡ §e+{amount} §6XP{level-suffix}"
  xp-level-suffix: " §8● §7Hoe Lv §6{level}"

  # Crop NPC / unlock flow
  crop-locked-level: "§c✗ You need farming level §e{level} §cto unlock this crop."
  crop-need-xp: "§c✗ Not enough XP! Need §e{amount} §cXP. §7(You have §e{available}§7)"
  crop-unlocked: "§a✔ Unlocked §e{crop}§a! §8(-{amount} XP)"
  crop-selected: "§a✔ Your crops in §6{zone} §awill now grow §e{crop}§a!"
  crop-must-unlock: "§c✗ Unlock this crop first via the Crop Changer NPC."

  # Zone wand
  wand-mode-enabled-1: "§6[Fleet] §eWand mode enabled for zone §6'{zone}'§e."
  wand-mode-enabled-2: "§7Click the §abottom corners§7 of your farm area."
  wand-mode-enabled-3: "§7Left-click → §aPos 1§7,  Right-click → §bPos 2§7."
  wand-mode-disabled: "§6[Fleet] §7Wand mode disabled."
  wand-pos1-set: "§a[Pos 1] §7Set to §f{location}"
  wand-pos2-set: "§b[Pos 2] §7Set to §f{location}"
  wand-different-worlds: "§c✗ Both corners must be in the same world. Re-select."
  wand-too-large: "§c✗ Zone too large ({amount} tiles). Max is {max}."
  wand-both-set: "§a✔ Both corners set! §eOpening crop selection..."

  # Hoe upgrade GUI
  upgrade-success: "§a✔ {enchant} §aupgraded to Level §6{level}§a! §8(-{amount} XP)"
  upgrade-too-expensive: "§c✗ Not enough XP! Need §e{amount} §c(You have §e{available}§c)"
  upgrade-unknown: "§cUnknown enchantment."
```
