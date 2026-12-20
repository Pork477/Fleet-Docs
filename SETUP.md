# Install and test a Fleet plugin

[All plugins](README.md) · [By game mode](MODES.md) · [Setup](SETUP.md)

1. Choose a plugin from the [directory](README.md). Check the Spigot listing for supported Minecraft and Java versions. Use a test server matching production.
2. Back up the world, plugin folders and economy data. Stop the server. Install one copy of the plugin JAR in plugins/. Player Shops declares Vault as required. Configure an economy provider for transactions.
3. Start the server and check the first error for the plugin ID in the [build table](VERSIONS.md). Let the plugin generate its files.
4. Run the first test in the plugin guide. Use an operator to issue items and a normal player to test access.
5. Compare [configuration examples](CONFIG.md), make one change and restart. Test again after reconnecting.

## Combining plugins

Record one baseline harvest, kill or sale. Repeat with exactly one perk active. Check inventory, wallet and uncollected drops. Add the next multiplier only after confirming the change. When testing Pickaxes with HarvesterHoe, compare currency.mode with the intended wallet before migrating any balances.
