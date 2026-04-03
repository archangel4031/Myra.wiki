There are three main ways to grant a Myra ability set.

### Option A: Grant from the Player State

This is the recommended multiplayer path.

1. Open your `AMyraPlayerState` Blueprint.
2. Add the ability set asset to `Default Ability Sets`.

What happens:

- `AMyraPlayerState::BeginPlay()` runs on the server
- it grants each listed ability set to its ASC
- those abilities and effects replicate through GAS

### Option B: Grant from the Character

Use this only when `bUsePlayerStateASC` is disabled.

1. Open your `AMyraCharacter` Blueprint.
2. Disable `bUsePlayerStateASC`.
3. Add the ability set asset to `Default Ability Sets`.

What happens:

- the character initializes its owned ASC
- on the server it grants each listed ability set

### Option C: Grant at runtime from Blueprint

`UMyraAbilitySystemComponent` exposes `Grant Ability Set` and `Remove Ability Set` as Blueprint-callable functions.

Typical use cases:

- equipping a weapon
- changing class/spec
- adding a temporary power mode
- removing a passive package on unequip

Important rule:

- grant and remove on the server

The underlying code checks authority during actual ability grant work.