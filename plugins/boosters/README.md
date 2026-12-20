# Fleet Boosters

[Fleet Series](../../README.md) · [Game modes](../../MODES.md) · [Setup](../../SETUP.md)

Run personal or global reward events.

**Events** · Listing 1.1.5 · Local descriptor 1.1.3 · [Version notes](../../VERSIONS.md)

## First test

Open /fleetboosters admin and choose one booster. Record the ordinary reward for one action. Activate the boost, repeat the action and check again after expiry.

The boss bar limit starts at five per player. If a multiplier has no effect, check integrations.yml and the specific booster definition.

## Commands

Aliases: boosters, fboosters, fb

- `/fleetboosters`
- `/fleetboosters inventory`
- `/fleetboosters active`
- `/fleetboosters team`
- `/fleetboosters thank`
- `/fleetboosters admin`

## Permissions

| Node | Default | Purpose |
| --- | --- | --- |
| `fleetboosters.use` | `true` | Allows opening the booster menu. |
| `fleetboosters.activate` | `true` | Allows activating booster items. |
| `fleetboosters.thank` | `true` | Allows thanking global booster activators. |
| `fleetboosters.flight.persist` | `false` | When granted, FleetBoosters will not remove this player's allow-flight when their flight booster ends. Use for staff who should always be able to fly. |
| `fleetboosters.admin` | `op` | Allows managing boosters. |
| `fleetboosters.admin.editor` | `op` | Allows opening and using the booster editor. |
| `fleetboosters.admin.give` | `op` | Allows giving virtual boosters. |
| `fleetboosters.admin.start` | `op` | Allows starting boosters. |
| `fleetboosters.admin.stop` | `op` | Allows stopping boosters. |
| `fleetboosters.admin.reload` | `op` | Allows reloading FleetBoosters. |
| `fleetboosters.admin.active` | `op` | Allows viewing all active boosters in admin screens. |
| `fleetboosters.admin.discord` | `op` | Allows viewing and reloading the Discord bot status GUI. |

## Default files

Compare these bundled examples with `plugins/FleetBoosters/` from your installed build. [Message reference](MESSAGES.md)

- [boosters/coins.yml](defaults/boosters/coins.yml)
- [boosters/crops.yml](defaults/boosters/crops.yml)
- [boosters/damage.yml](defaults/boosters/damage.yml)
- [boosters/drops.yml](defaults/boosters/drops.yml)
- [boosters/flight.yml](defaults/boosters/flight.yml)
- [boosters/flyspeed.yml](defaults/boosters/flyspeed.yml)
- [boosters/harvester.yml](defaults/boosters/harvester.yml)
- [boosters/speed.yml](defaults/boosters/speed.yml)
- [boosters/xp.yml](defaults/boosters/xp.yml)
- [config.yml](defaults/config.yml)
- [discord.yml](defaults/discord.yml)
- [integrations.yml](defaults/integrations.yml)

## Plugin metadata

Reference only. The server reads these declarations inside the JAR. Optional load order entries do not guarantee compatibility.

```yaml
softdepend:
  - PlaceholderAPI
  - Vault
  - Essentials
  - EssentialsX
  - AuraSkills
  - AureliumSkills
  - BattlePass
  - AdvancedBattlePass
  - CyberLevels
  - DeluxeSellwands
  - DeluxeSellWands
  - EcoJobs
  - ecoJobs
  - EconomyShopGUI
  - EconomyShopGUI-Premium
  - ShopGUIPlus
  - EcoSkills
  - ecoSkills
  - Jobs
  - JobsReborn
  - mcMMO
  - mcMMO-Classic
  - FleetSellPortals
  - FleetCoins
  - FleetServerSelector
  - HarvesterHoe
  - FleetHarvesterHoes
  - FleetHarvesterHoe
  - HarvesterHoes
  - RivalPickaxes
  - RivalHarvesterHoes
  - RivalHoes
  - RivalHarvesterHoe
  - RivalFishingRods
  - RivalRods
  - RivalMobSwords
  - RivalPets
  - RivalCredits
  - RivalExpShop
  - RivalEXPShop
  - SuperiorSkyblock2
  - SuperiorSkyblock
  - BentoBox
  - BSkyBlock
  - AOneBlock
  - AcidIsland
  - Boxed
  - CaveBlock
  - SkyGrid
  - ASkyBlock
  - IridiumSkyblock
  - IridiumSkyblock2
  - FabledSkyBlock
  - FabledSkyblock
  - OraxenSkyBlock
  - WildSkyBlock
  - JetsSkyblock
  - Towny
  - TownyAdvanced
  - PlotSquared
  - Prison
  - AdvancedPrison
  - PrisonMines
  - PrisonCells
  - JetsPrisonCells
  - JetsPrisonMines
  - Lands
  - Kingdoms
  - KingdomsX
  - Factions
  - FactionsUUID
  - SaberFactions
  - MassiveCore
  - Clans
  - SimpleClans
  - OwnerTeams
  - Teams
  - BetterTeams
  - UltimateTeams
  - Parties

commands:
  fleetboosters:
    description: Opens the FleetBoosters menu.
    aliases: [boosters, fboosters, fb]
    usage: /fleetboosters [inventory|active|team|thank|admin]

permissions:
  fleetboosters.use:
    description: Allows opening the booster menu.
    default: true
  fleetboosters.activate:
    description: Allows activating booster items.
    default: true
  fleetboosters.thank:
    description: Allows thanking global booster activators.
    default: true
  fleetboosters.flight.persist:
    description: When granted, FleetBoosters will not remove this player's allow-flight when their flight booster ends. Use for staff who should always be able to fly.
    default: false
  fleetboosters.admin:
    description: Allows managing boosters.
    default: op
    children:
      fleetboosters.admin.editor: true
      fleetboosters.admin.give: true
      fleetboosters.admin.start: true
      fleetboosters.admin.stop: true
      fleetboosters.admin.reload: true
      fleetboosters.admin.active: true
      fleetboosters.admin.discord: true
  fleetboosters.admin.editor:
    description: Allows opening and using the booster editor.
    default: op
  fleetboosters.admin.give:
    description: Allows giving virtual boosters.
    default: op
  fleetboosters.admin.start:
    description: Allows starting boosters.
    default: op
  fleetboosters.admin.stop:
    description: Allows stopping boosters.
    default: op
  fleetboosters.admin.reload:
    description: Allows reloading FleetBoosters.
    default: op
  fleetboosters.admin.active:
    description: Allows viewing all active boosters in admin screens.
    default: op
  fleetboosters.admin.discord:
    description: Allows viewing and reloading the Discord bot status GUI.
    default: op
```
