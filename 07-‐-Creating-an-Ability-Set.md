This is the most important runtime asset in Myra.

### Step 6: Create a `Myra Ability Set` data asset

Because custom asset actions are not fully registered, create it like this:

1. In the Content Browser, right-click.
2. Choose `Miscellaneous -> Data Asset`.
3. Pick `Myra Ability Set`.
4. Name it something like `DA_PlayerAbilitySet` or `DA_SwordAbilitySet`.

Inside the asset you can fill three arrays.

### `Granted Gameplay Abilities`

Each entry contains:

- `AbilityClass`
- `AbilityLevel`
- `InputTag`

Example:

- `AbilityClass = GA_DefaultAttack`
- `AbilityLevel = 1`
- `InputTag = Input.Ability.Slot1`

Important:

- Myra stores the input tag on the granted ability spec
- later, the input helper activates abilities by matching that tag

### `Granted Attribute Sets`

Use this when you want to add custom attribute set classes beyond the built-in base set.

Important:

- you do not need to add `UMyraAttributeSet` here just to get health/mana/stamina
- `AMyraPlayerState` already owns one
- the owned-ASC version of `AMyraCharacter` already owns one

Use this array for:

- custom combat stats
- elemental resistances
- ammo attributes
- movement-specific stats

### `Granted Gameplay Effects`

Use this for startup effects such as:

- passive buffs
- persistent tags
- initial resource setup

This is also a valid place for your default stat initialization effect, but choose one startup location and stay consistent.
