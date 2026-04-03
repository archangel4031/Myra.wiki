### Dependencies already expected by Myra

The plugin expects these Unreal systems to be available:

- Gameplay Ability System
- Gameplay Tags
- Gameplay Effects
- Enhanced Input

The plugin already enables `GameplayAbilities` and `EnhancedInput` in `Myra.uplugin`.

### Recommended first decision: where should the ASC live?

Myra supports two setups.

#### Option 1: Multiplayer / respawn-safe setup

Use:

- `AMyraPlayerState`
- `AMyraCharacter` with `bUsePlayerStateASC = true`

Use this when:

- you have multiplayer
- your character can die and respawn
- you want cooldowns and active effects to live on the player state instead of being lost with the pawn

#### Option 2: Single-player / simple AI setup

Use:

- `AMyraCharacter` with `bUsePlayerStateASC = false`

Use this when:

- the project is single-player
- the pawn can own its own ASC
- you want the simplest setup

If you are not sure, use Option 1.