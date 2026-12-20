# Default configurations

[All plugins](README.md) · [By game mode](MODES.md) · [Setup](SETUP.md)

Open a YAML file to compare settings. Use the file list for individual boosters, pets, menus and mob definitions. Discord connection values are blank. Keep private tokens on your server.

| Plugin | Core settings | All examples |
| --- | --- | --- |
| [Harvester Hoes](plugins/harvester-hoes/README.md) | [config.yml](plugins/harvester-hoes/defaults/config.yml) | [1 files](plugins/harvester-hoes/README.md#default-files) |
| [Pickaxes](plugins/pickaxes/README.md) | [config.yml](plugins/pickaxes/defaults/config.yml) | [1 files](plugins/pickaxes/README.md#default-files) |
| [Swords](plugins/swords/README.md) | [config.yml](plugins/swords/defaults/config.yml) | [2 files](plugins/swords/README.md#default-files) |
| [Pets](plugins/pets/README.md) | [config.yml](plugins/pets/defaults/config.yml) | [8 files](plugins/pets/README.md#default-files) |
| [Island Mines](plugins/island-mines/README.md) | [config.yml](plugins/island-mines/defaults/config.yml) | [1 files](plugins/island-mines/README.md#default-files) |
| [Generators](plugins/generators/README.md) | [config.yml](plugins/generators/defaults/config.yml) | [1 files](plugins/generators/README.md#default-files) |
| [Spawner Stack](plugins/spawner-stack/README.md) | [config.yml](plugins/spawner-stack/defaults/config.yml) | [1 files](plugins/spawner-stack/README.md#default-files) |
| [Sell Portals](plugins/sell-portals/README.md) | [config.yml](plugins/sell-portals/defaults/config.yml) | [1 files](plugins/sell-portals/README.md#default-files) |
| [Player Shops](plugins/player-shops/README.md) | [config.yml](plugins/player-shops/defaults/config.yml) | [1 files](plugins/player-shops/README.md#default-files) |
| [Boosters](plugins/boosters/README.md) | [config.yml](plugins/boosters/defaults/config.yml) | [12 files](plugins/boosters/README.md#default-files) |
| [Monthly Crates](plugins/monthly-crates/README.md) | [config.yml](plugins/monthly-crates/defaults/config.yml) | [1 files](plugins/monthly-crates/README.md#default-files) |

## Change one setting safely

Stop the test server and back up its plugin folder. For example, change wheel.height in FleetMonthly/config.yml from 1.20 to 1.50. Restart, open one crate and compare the animation height. Restore the old value if it overlaps nearby blocks.

Never replace player inventories, balances, mine locations or placed portals with an example. FleetMonthly creates crates.yml at runtime. FleetSellPortals uses portals.yml for placed portal data.
