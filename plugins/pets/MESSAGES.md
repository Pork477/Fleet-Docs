# Fleet Pets messages

[Plugin guide](README.md) · [All messages](../../MESSAGES.md)

messages.yml. Keep placeholders, capitalization and color codes intact. Change one phrase and trigger that event on a test server.

```yaml
# Chat text. Use & for colors. Keep placeholders such as {pet} and {tier}.
prefix: '&bFleetPets &8» &f'
received: 'You received {pet}&f!'
fused: 'Fused {pet} &fto tier {tier}!'
prompt-suffix: ' &7(Type cancel to return.)'
you-need-fleetpets-admin: 'You need fleetpets.admin.'
reloaded-pet-settings: 'Reloaded pet settings.'
admin-command-usage: '/pets admin list, /pets admin reload, /pets admin give <player> <pet> or /pets admin egg <player> <egg> [1-16]'
help-collection: '&b/pets &7— manage equipped pets, fusion and storage.'
help-eggs: '&b/pets help &7— show this guide. Right-click eggs to hatch.'
help-admin: '&6/pets admin &7— open the pet and egg workshop.'
this-egg-has-no-available-pets: 'This egg has no available pets.'
your-pet-storage-is-full: 'Your pet storage is full.'
ids-use-1-40-lowercase-letters-digits-underscores-or-dashes: 'IDs use 1–40 lowercase letters, digits, underscores or dashes.'
enter-a-visible-name: 'Enter a visible name.'
enter-a-perk-name: 'Enter a perk name.'
choose-an-external-permission-node: 'Choose an external permission node.'
enter-a-name: 'Enter a name.'
enter-a-command: 'Enter a command.'
that-egg-already-exists: 'That egg already exists.'
recipient-must-be-online: 'Recipient must be online.'
unknown-reward: 'Unknown reward.'
choose-1-to-16-eggs: 'Choose 1 to 16 eggs.'
recipient-s-pet-storage-is-full: 'Recipient''s pet storage is full.'
select-a-pet-below-to-equip-it: 'Select a pet below to equip it.'
your-equip-slots-are-full: 'Your equip slots are full.'
fusion-needs-pair: 'Fusion requires a stored duplicate of the same tier and a pet below the tier cap.'

# Workshop chat prompts and delivery receipts.
prompt-new-pet: 'Enter your new pet''s display name. Color codes are supported.'
prompt-pet-name: 'Enter the new display name.'
prompt-texture: 'Paste the Minecraft Heads Value, texture hash, or texture URL.'
prompt-new-perk: 'Name the reusable perk.'
prompt-permission: 'Enter a permission node.'
prompt-perk-name: 'Enter a new perk name.'
prompt-command: 'Enter a console command. Tokens: {player}, {tier}, {pet}. Type clear to disable.'
prompt-interval: 'Enter seconds between commands (minimum 1).'
prompt-new-pool: 'Enter a new egg ID.'
prompt-weight: 'Enter hatch weight. Zero removes this outcome.'
prompt-egg-count: 'How many eggs? (1–16)'
prompt-perk-amount: 'Enter {unit} per tier (0 removes it).'
delivered-eggs: 'Delivered {given} of {requested} eggs to {player}.'
delivered-pet: 'Delivered {pet} to {player}.'

unknown-pet-type: 'This pet type is unavailable.'
```
