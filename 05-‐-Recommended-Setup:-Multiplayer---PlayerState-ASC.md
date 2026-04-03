This is the main setup path for a character that uses Myra correctly in a multiplayer-ready way.

### Step 1: Create a Player State Blueprint

1. Create a Blueprint class based on `AMyraPlayerState`.
2. Name it something like `BP_MyraPlayerState`.
3. In its defaults, find `Default Ability Sets`.
4. Leave it empty for now if you have not created any ability sets yet.

What this does:

- the PlayerState will own the ASC
- it will also own the default `UMyraAttributeSet`
- on the server, it grants every asset listed in `Default Ability Sets`

### Step 2: Create a Character Blueprint

1. Create a Blueprint class based on `AMyraCharacter`.
2. Name it something like `BP_MyraCharacter`.
3. In defaults, leave `bUsePlayerStateASC` enabled.
4. Set the skeletal mesh and movement settings the normal Unreal way, unless you plan to use `CharacterData`
5. Optionally set `Default Attribute Init Effect` if you want the character itself to apply the init effect

What this does:

- the character will use the PlayerState's ASC
- on possession and on client PlayerState replication, it will call `InitAbilityActorInfo(PlayerState, Character)`
- then it binds health listeners

### Step 3: Link the Game Mode

1. Open your GameMode Blueprint.
2. Set `PlayerStateClass` to your Myra PlayerState Blueprint.
3. Set `DefaultPawnClass` to your Myra Character Blueprint.
4. Set the map or project defaults to use this GameMode.

This is the actual link between:

- the player state that owns the ASC
- the character that acts as the avatar

Without this step, the character will not find the expected Myra player state.

### Step 4: Create an Attribute Initialization Gameplay Effect

You need one effect that sets starting values such as health and mana.

Create a new Gameplay Effect Blueprint:

1. Set `Duration Policy` to `Instant`.
2. Add modifiers that `Override` the attributes you want.

Typical modifiers:

- `Health = 100`
- `MaxHealth = 100`
- `Mana = 50`
- `MaxMana = 50`
- `Stamina = 100`
- `MaxStamina = 100`

Use the base attributes from `UMyraAttributeSet`.

Where to assign this effect:

- either `AMyraCharacter.DefaultAttributeInitEffect`
- or `UMyraCharacterData.DefaultAttributeInitEffect`
- or inside an ability set as a granted startup effect

Recommendation:

- use one main init effect in one place only
- do not apply the same stat-setup effect from multiple places unless that is intentional