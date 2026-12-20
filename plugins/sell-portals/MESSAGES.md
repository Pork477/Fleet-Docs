# Fleet Sell Portals messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

config.yml → messages. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
messages:
  no-permission: '&cYou do not have permission to do that.'
  usage: '&cUsage: /sellportal <give|reload|admin> [player] [amount]'
  give-usage: '&cUsage: /sellportal give <player> [amount]'
  player-not-found: '&cThat player is not online.'
  player-only: '&cOnly players can use that command.'
  invalid-amount: '&cAmount must be a positive number.'
  given: '&aGave {amount} sell portal(s) to {player}.'
  received: '&aYou received {amount} sell portal(s).'
  reloaded: '&aFleetSellPortals has been reloaded.'
  placed: '&aSell portal placed.'
  removed: '&eSell portal removed.'
  portal-returned: '&aYour sell portal item was returned.'
  blocked: '&cThere is not enough clear space to create a full sell portal.'
  portal-limit-reached: '&cYou have reached your sell portal limit ({limit}).'
  skyblock-not-island: '&cYou must place sell portals inside a SkyBlock island.'
  skyblock-place-denied: '&cYou can only place sell portals on an island you own or are a member of.'
  portal-gone: '&cThat sell portal no longer exists.'
  not-owner: '&cOnly the portal owner can do that.'
  no-collect-permission: '&cYou are not invited to use this sell portal.'
  empty-balance: '&cThis sell portal has no claimable balance.'
  withdrawn: '&aWithdrew {amount} from this sell portal.'
  upgraded: '&aUpgraded this sell portal max balance by {amount} for {cost}.'
  multiplier-upgraded: '&aUpgraded this sell portal multiplier by {amount} for {cost}.'
  not-enough-money: '&cYou need {cost} to buy that upgrade.'
  auto-sell-enabled: '&aAuto sell is now enabled for this portal.'
  auto-sell-disabled: '&eAuto sell is now disabled for this portal.'
  invited: '&aInvited {player} to collect from this sell portal.'
  no-vault-delete: '&cThis portal has a balance, but Vault economy is unavailable or balance deletion is disabled.'
  island-cleanup: '&eDeleted {portals} sell portal(s) from your removed island and deposited {amount} to your account.'
  admin-teleported: '&aTeleported to sell portal.'
  admin-deleted: '&eDeleted sell portal and paid any balance to the owner.'
  admin-delete-failed: '&cCould not delete that portal because its balance could not be paid.'
  admin-cleanup: '&eCleaned up {amount} invalid sell portal(s).'
  admin-panel-unavailable: '&cThe admin panel is not ready yet.'
  no-vault: '&cVault economy is not available. Install Vault and an economy plugin before portals can sell items.'
```
