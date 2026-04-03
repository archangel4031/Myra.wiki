Because the base plugin sends `GameEvent.Death` but does not add `State.Dead`, you have two practical options.

### Option A: Use the event only

Treat `GameEvent.Death` as your death trigger and react to it in an ability or Blueprint flow.

### Option B: Add `State.Dead` yourself

If you want `AMyraCharacter::OnDeath()` and `OnDeathEvent` to fire through the built-in death-tag listener, make sure something adds `State.Dead` when health reaches `0`.

Typical places to do that:

- a death gameplay effect
- a death ability triggered by `GameEvent.Death`
- a Blueprint reaction to the death event

## Runtime Grant/Remove Use Cases

One of Myra's strongest features is treating ability content as packages.

Examples:

### Equip a weapon

Grant:

- weapon attack ability
- reload ability
- weapon-specific attribute set
- weapon passive effect

When unequipped:

- call `Remove Ability Set`

### Enter a special form

Grant:

- transformation abilities
- special movement effect
- special UI-driving tags

When form ends:

- remove the set

### Add a temporary buff package

Grant:

- one passive ability
- one duration-based effect

Then remove it later.