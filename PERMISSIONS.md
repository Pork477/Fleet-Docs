# Permission defaults

[All plugins](README.md) · [By game mode](MODES.md) · [Setup](SETUP.md)

Read true as granted by default, op as operator access and false as no default grant. Permission managers can override these values. Check the plugin guide for inherited child permissions. Test with a non-operator account before granting staff nodes.

| Plugin | Node | Default | Effect |
| --- | --- | --- | --- |
| [Harvester Hoes](plugins/harvester-hoes/README.md) | `harvesterhoe.use` | `true` | Allows using the Fleet Harvester Hoe |
| [Harvester Hoes](plugins/harvester-hoes/README.md) | `harvesterhoe.admin` | `op` | Allows admin commands (give, zone management, npc management, reload, wand) |
| [Pickaxes](plugins/pickaxes/README.md) | `fleetpickaxes.use` | `true` | Use Fleet Pickaxes and the enchantment menu. |
| [Pickaxes](plugins/pickaxes/README.md) | `fleetpickaxes.admin` | `op` | Manage Pickaxe progression, give items, and reload configuration. |
| [Swords](plugins/swords/README.md) | `fleetswords.use` | `true` | Use Fleet Swords and the enchantment menu. |
| [Swords](plugins/swords/README.md) | `fleetswords.admin` | `op` | Manage Sword progression, give items, and reload configuration. |
| [Pets](plugins/pets/README.md) | `fleetpets.admin` | `op` | Manage the plugin |
| [Pets](plugins/pets/README.md) | `fleetpets.use` | `true` | Use player features |
| [Pets](plugins/pets/README.md) | `fleetpets.storage.<number>` | Override | Raise collection capacity |
| [Pets](plugins/pets/README.md) | `fleetpets.equip.<number>` | Override | Set companion slots |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.admin` | `op` | Full Island Mines admin access. |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.admin.give` | `op` | Allows giving island mine items. |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.admin.menu` | `op` | Allows opening the admin mine browser. |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.admin.reload` | `op` | Allows reloading the plugin config. |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.place` | `true` | Allows placing island mine items when placement permission is required in config. |
| [Island Mines](plugins/island-mines/README.md) | `islandmines.limit.bypass` | `op` | Bypasses the per-player island mine limit. |
| [Generators](plugins/generators/README.md) | `fleetgenerators.admin` | `op` | Allows use of FleetGenerators admin commands. |
| [Generators](plugins/generators/README.md) | `fleetgenerators.place` | `true` | Allows placing generator items. |
| [Generators](plugins/generators/README.md) | `fleetgenerators.break` | `op` | Allows breaking generators. |
| [Spawner Stack](plugins/spawner-stack/README.md) | `fleetspawners.admin` | `op` | Allows FleetSpawners admin commands. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.admin` | `op` | Allows use of all FleetSellPortals admin commands and the admin panel. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.give` | `op` | Allows giving sell portal items. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.reload` | `op` | Allows reloading FleetSellPortals config. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.remove` | `op` | Allows removing placed sell portals. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.panel` | `op` | Allows opening the admin panel. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.bypass.limit` | `op` | Bypasses sell portal placement limits. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.bypass.skyblock` | `op` | Bypasses SkyBlock island placement checks. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.limit.1` | `false` | Allows placing up to 1 sell portal. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.limit.3` | `false` | Allows placing up to 3 sell portals. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.limit.5` | `false` | Allows placing up to 5 sell portals. |
| [Sell Portals](plugins/sell-portals/README.md) | `fleetsellportals.limit.10` | `false` | Allows placing up to 10 sell portals. |
| [Player Shops](plugins/player-shops/README.md) | `fleetplayershops.admin` | `op` | Allows giving blank player shop blocks. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.use` | `true` | Allows opening the booster menu. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.activate` | `true` | Allows activating booster items. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.thank` | `true` | Allows thanking global booster activators. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.flight.persist` | `false` | When granted, FleetBoosters will not remove this player's allow-flight when their flight booster ends. Use for staff who should always be able to fly. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin` | `op` | Allows managing boosters. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.editor` | `op` | Allows opening and using the booster editor. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.give` | `op` | Allows giving virtual boosters. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.start` | `op` | Allows starting boosters. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.stop` | `op` | Allows stopping boosters. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.reload` | `op` | Allows reloading FleetBoosters. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.active` | `op` | Allows viewing all active boosters in admin screens. |
| [Boosters](plugins/boosters/README.md) | `fleetboosters.admin.discord` | `op` | Allows viewing and reloading the Discord bot status GUI. |
| [Monthly Crates](plugins/monthly-crates/README.md) | `fleetmonthly.open` | `true` | Open a crate |
| [Monthly Crates](plugins/monthly-crates/README.md) | `fleetmonthly.admin` | `op` | Manage the plugin |
| [Monthly Crates](plugins/monthly-crates/README.md) | `fleetmonthly.get` | `op` | Claim a crate |
| [Monthly Crates](plugins/monthly-crates/README.md) | `fleetmonthly.give` | `op` | Give a crate |
