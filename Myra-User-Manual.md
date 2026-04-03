## What This Plugin Is For

Myra is a helper layer on top of Unreal's Gameplay Ability System. It is designed so a user can do most setup in Blueprint and data assets instead of hand-writing the usual GAS boilerplate.

The plugin gives you:

- a ready-made `AbilitySystemComponent` subclass
- a ready-made base attribute set
- a ready-made base gameplay ability class
- a data asset for granting groups of abilities/effects/attribute sets
- an optional player-state setup for multiplayer
- an optional character-data workflow
- an editor wizard that generates new native attribute set classes for you

Important limitation:

- custom attribute sets are still native C++ classes in Unreal
- Myra helps by generating that code for you
- You still have to compile the project after generation

## Before You Start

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

## Important Current Behavior You Should Know Up Front

These points matter during setup:

1. Myra does not automatically bind Enhanced Input actions to gameplay tags for you.
2. Myra's pawn extension component is not auto-hooked by `AMyraCharacter`; if you use it, you must wire its readiness functions manually.
3. Health reaching `0` sends `GameEvent.Death`, but the base code does not automatically add `State.Dead`.
4. The built-in base attribute set already exists on `AMyraPlayerState` and on the owned-ASC version of `AMyraCharacter`.
5. The editor wizard generates new C++ files, then you compile the project.
6. The editor module does not fully register custom asset factories yet, so the safest way to create Myra data assets is through `Miscellaneous -> Data Asset`.

## Core Concepts in Plain Language

### `UMyraAbilitySystemComponent`

This is the ASC you will work with.

Use it to:

- grant an ability set
- remove an ability set
- apply an effect to self
- read attribute values
- listen for attribute changes

### `UMyraAttributeSet`

This is the default stat class already included by the plugin.

It contains:

- `Health`
- `MaxHealth`
- `Mana`
- `MaxMana`
- `Stamina`
- `MaxStamina`
- `Damage`
- `Healing`

`Damage` and `Healing` are meta attributes. That means:

- effects apply to `Damage` or `Healing`
- the attribute set converts them into health changes
- you usually do not read them directly in UI

### `UMyraGameplayAbility`

This is the class your ability Blueprints should derive from.

It adds:

- activation policy
- convenience functions for character/ASC access
- cost and cooldown query helpers

### `UMyraAbilitySet`

This is the main user-facing runtime asset.

An ability set can contain:

- ability classes to grant
- extra attribute set classes to spawn on the ASC
- gameplay effects to apply immediately on grant

This is the easiest way to give a character a package of GAS content.

### `UMyraCharacterData`

This is optional.

Use it if you want one asset to describe:

- mesh
- animation blueprint
- startup ability sets
- startup attribute effect
- movement speed

This asset is applied by `UMyraPawnExtensionComponent`.

### `UMyraAttributeDefinition`

This is an editor-only authoring asset.

Use it to define a custom attribute set, then run the wizard to generate the C++ class.

## Recommended Setup: Multiplayer / PlayerState ASC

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

## Creating Abilities

### Step 5: Create a Gameplay Ability Blueprint

1. Create a Blueprint class derived from `UMyraGameplayAbility`.
2. Name it something like `GA_Fireball`, `GA_Dash`, or `GA_DefaultAttack`.
3. Open the ability Blueprint and configure the usual GAS fields:
   - ability tags
   - activation owned tags
   - block tags
   - cost gameplay effect
   - cooldown gameplay effect
4. Implement the ability logic in Blueprint using the normal GAS Blueprint events and tasks.

Useful Myra-specific fields:

- `ActivationPolicy`
  - `OnInputTriggered`: normal player input ability
  - `OnGranted`: passive ability that auto-activates when granted
  - `OnSpawn`: auto-activates when avatar setup happens

Useful Myra-specific helper functions:

- `GetMyraCharacter()`
- `GetMyraAbilitySystemComponent()`
- `GetAbilityCostAmount()`
- `GetAbilityCooldownDuration()`
- `GetAbilityCooldownTimeRemaining()`

### Cost and cooldown setup

Costs and cooldowns still use standard GAS gameplay effects.

Typical pattern:

1. Create a cost Gameplay Effect that subtracts mana or stamina.
2. Create a cooldown Gameplay Effect with a duration and cooldown tags.
3. Assign them in the ability Blueprint.

Myra's helpers simply make those values easier to read for UI.

## Creating an Ability Set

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

## Granting the Ability Set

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

## Binding Input to Abilities

This is the part most users expect to be automatic, but in the current plugin it is manual.

### Step 7: Create Input Actions and Mapping Contexts

Create the usual Enhanced Input assets:

- input actions such as `IA_Ability1`, `IA_Ability2`
- a mapping context that binds keys or buttons to those actions

### Step 8: On each input event, activate by gameplay tag

In Blueprint, when an input action starts:

1. get the player's `UMyraAbilitySystemComponent`
2. call `Activate Ability By Tag`
3. pass the matching gameplay tag

Examples:

- `Input.Ability.Slot1`
- `Input.Ability.Slot2`
- `Input.Ability.Confirm`
- `Input.Ability.Cancel`

When the input action completes:

1. call `Release Ability By Tag`
2. pass the same gameplay tag

This is the tag matching chain:

```text
Input Action event
  -> Activate Ability By Tag(Input.Ability.Slot1)
      -> ASC TryActivateAbilitiesByTag(Input.Ability.Slot1)
          -> any granted ability spec with that tag can activate
```

Important:

- Myra does not convert input actions into gameplay tags automatically
- you must deliberately pass the same tag you stored in the ability set entry

## Creating and Using Attribute Sets

There are two situations:

- you want to use the built-in base attributes only
- you want to add your own custom attributes

### Using only the built-in base attributes

You already have:

- `Health`
- `MaxHealth`
- `Mana`
- `MaxMana`
- `Stamina`
- `MaxStamina`
- `Damage`
- `Healing`

If these are enough, you do not need to generate any new attribute set.
### Creating a custom attribute set with the wizard

This is the beginner-friendly path for adding custom attributes without hand-writing the class.

#### Step 9: Create a `Myra Attribute Definition` data asset

1. Right-click in the Content Browser.
2. Choose `Miscellaneous -> Data Asset`.
3. Pick `Myra Attribute Definition`.
4. Name it something like `DA_CombatAttributes`.

Fill these fields:

- `AttributeSetName`
  - example: `Combat`
- `Attributes`
  - add one entry per attribute

Each attribute entry includes:

- `AttributeName`
- `DefaultValue`
- `bCreateMaxAttribute`
- `MaxDefaultValue`
- `bReplicated`
- `bIsMetaAttribute`
- `Tooltip`

Examples:

- `Armor`
  - default `10`
  - create max attribute `false`
- `Shield`
  - default `50`
  - create max attribute `true`
  - max default `50`
- `IncomingBleed`
  - mark as meta attribute if you want to process it manually later

Rules enforced by validation:

- names cannot be empty
- names must start with a letter
- names must be alphanumeric or underscore
- names cannot be duplicated

#### Step 10: Run the Attribute Set Wizard

1. In the editor menu, open `Tools -> Myra -> Attribute Set Wizard...`
2. Select your `Myra Attribute Definition` asset.
3. Choose an output directory.
4. Decide whether overwriting is allowed.
5. Click `Generate Attribute Set`.

What the wizard does:

- creates a new `.h`
- creates a new `.cpp`
- writes replication code
- writes accessors
- writes clamping code for max attributes
- writes placeholder meta-attribute handling code

#### Step 11: Compile the project

After generation, compile the project by one of these methods:

1. click the Unreal editor `Compile` button
2. use Live Coding
3. build from Visual Studio or Rider

Until you compile, Unreal does not know about the new native class.

#### Step 12: Add the generated class to an ability set

Once compiled:

1. reopen your Myra ability set asset
2. add the generated attribute set class in `Granted Attribute Sets`

That is what actually places the new attribute set instance on the ASC at runtime.

## Creating Damage and Healing Effects

The built-in `UMyraAttributeSet` expects damage and healing to go through meta attributes.

### Damage effect

Create a Gameplay Effect Blueprint:

1. set `Duration Policy` to `Instant`
2. add a modifier for `Damage`
3. use an additive value such as `20`

What happens:

- the effect adds to `Damage`
- `UMyraAttributeSet::PostGameplayEffectExecute()` reads `Damage`
- it subtracts that amount from `Health`
- then it resets `Damage` back to `0`

### Healing effect

Create another Gameplay Effect Blueprint:

1. set `Duration Policy` to `Instant`
2. add a modifier for `Healing`
3. use an additive value such as `15`

What happens:

- the effect adds to `Healing`
- the attribute set adds that amount to `Health`
- then it resets `Healing` back to `0`

### Health clamping

Myra automatically clamps:

- `Health` between `0` and `MaxHealth`
- `Mana` between `0` and `MaxMana`
- `Stamina` between `0` and `MaxStamina`

## Linking the Player State and Character Correctly

This is one of the most important parts of using the plugin.

### What the code does automatically

If your character uses the player-state ASC path:

- server: `PossessedBy()` calls `InitAbilitySystemForPlayerState()`
- client: `OnRep_PlayerState()` calls `InitAbilitySystemForPlayerState()`

That function:

1. gets the `AMyraPlayerState`
2. gets its `UMyraAbilitySystemComponent`
3. stores it in the character
4. calls `InitAbilityActorInfo(PlayerState, Character)`

This is the actual GAS link between owner and avatar.

### What you must do in project setup

You must make sure:

1. your GameMode really uses the Myra PlayerState class
2. your character really inherits from `AMyraCharacter`
3. `bUsePlayerStateASC` is left enabled

If any of those are wrong, the character will not find the expected ASC.

## Optional Workflow: Character Data + Pawn Extension Component

Use this when you want a data-driven archetype asset that configures visuals and startup content together.

### What `CharacterData` contains

`UMyraCharacterData` can hold:

- `CharacterMesh`
- `AnimationBlueprint`
- `AbilitySets`
- `DefaultAttributeInitEffect`
- `WalkSpeed`
- `SprintSpeed`

Important current behavior:

- `WalkSpeed` is applied
- `SprintSpeed` exists in the asset but is not currently applied by the code

### Step 13: Create a `Myra Character Data` asset

1. Right-click in the Content Browser.
2. Choose `Miscellaneous -> Data Asset`.
3. Pick `Myra Character Data`.
4. Fill in the mesh, anim BP, ability sets, and init effect.

### Step 14: Add `MyraPawnExtensionComponent` to the character Blueprint

1. Open your character Blueprint.
2. Add `Myra Pawn Extension Component`.
3. Set its `CharacterData` reference to the asset you created.

### Step 15: Manually wire readiness events

This is the part you must not skip.

The component expects these functions to be called:

- `HandlePlayerStateReplicated()`
- `HandleAvatarSet()`
- `HandleControllerChanged()`

The current plugin code does not call them automatically from `AMyraCharacter`.

Practical Blueprint wiring idea:

1. after the player state becomes valid, call `HandlePlayerStateReplicated`
2. after the ASC has been initialized and avatar info is valid, call `HandleAvatarSet`
3. once the pawn is possessed or controlled, call `HandleControllerChanged`

Only after all three are true will the component:

- grant `CharacterData.AbilitySets` on the server
- apply `CharacterData.DefaultAttributeInitEffect` on the server
- swap mesh and animation class
- apply walk speed

### When to use this system

Use `CharacterData` if you want:

- one asset per hero/class/archetype
- mesh and GAS startup content kept together
- a higher-level config workflow

Avoid it if you want:

- the simplest possible setup
- all startup logic driven directly from the character and player state defaults

## Single-Player / AI Setup

If you do not want the ASC on the player state:

### Step 16: Use the owned ASC path

1. Create a Blueprint derived from `AMyraCharacter`
2. disable `bUsePlayerStateASC`
3. put your ability sets in the character's `Default Ability Sets`
4. assign the character's `Default Attribute Init Effect`

What happens:

- the character uses `OwnedAbilitySystemComponent`
- owner and avatar are both the character
- default ability sets are granted on the server
- init effect is applied on the server

This is a good path for:

- AI enemies
- very small single-player projects
- quick prototypes

## Reading Attributes and Updating UI

There are two good event sources.

### Option A: Listen on the ASC

`UMyraAbilitySystemComponent` exposes:

- `OnAttributeChanged`

This gives:

- the attribute that changed
- old value
- new value

Good for:

- generic UI systems
- one widget handling multiple stats

### Option B: Listen on the character

`AMyraCharacter` exposes:

- `OnHealthChanged`
- `OnDeathEvent`

Good for:

- health bars
- hit flash logic
- death reactions

Important current limitation:

- `OnDeathEvent` depends on `State.Dead` being added
- health reaching `0` alone does not currently add that tag in the base plugin

## How to Trigger Death Properly in the Current Plugin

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

## Troubleshooting

### My abilities are not activating

Check:

1. was the ability actually granted through an ability set?
2. did the grant happen on the server?
3. does the input event call `Activate Ability By Tag` with the same tag used in the ability set?
4. can the ability activate according to its normal GAS rules?
5. is the character using the correct ASC path?

### My character has no attributes

Check:

1. are you reading from the correct ASC?
2. are you using the built-in base attribute set or did you forget to grant your custom one?
3. did you compile after generating a new attribute set?

### My generated attribute set class does not appear in the editor

Check:

1. did the wizard finish successfully?
2. did you compile the project afterward?
3. did Unreal reload the module after compile?

### Health reaches zero but my death event does not fire

This is the current code behavior unless you also add `State.Dead`.

Remember:

- `GameEvent.Death` is sent automatically
- `State.Dead` is not added automatically by the base attribute set

### My `CharacterData` is not being applied

Check:

1. did you add `MyraPawnExtensionComponent` to the character?
2. did you assign the `CharacterData` asset on that component?
3. did you manually call:
   - `HandlePlayerStateReplicated`
   - `HandleAvatarSet`
   - `HandleControllerChanged`

Until all required readiness flags are set, the component will not apply the data.

## Suggested Minimal Beginner Workflow

If you want the least complicated path to getting something working:

1. make a `BP_MyraPlayerState` from `AMyraPlayerState`
2. make a `BP_MyraCharacter` from `AMyraCharacter`
3. set the GameMode to use them
4. create one init Gameplay Effect for starting stats
5. create one ability Blueprint from `UMyraGameplayAbility`
6. create one `Myra Ability Set` data asset
7. put the ability in the set and give it `Input.Ability.Slot1`
8. assign the ability set to the player state's `Default Ability Sets`
9. bind an input action in Blueprint and call `Activate Ability By Tag(Input.Ability.Slot1)`

That gives you a clean first end-to-end test of the plugin.

## Sample Assets Included in This Project

This project already contains example assets you can inspect for guidance:

- `Content/MyraBP/BPMyraCharacter`
- `Content/MyraBP/BPMyraPlayerState`
- `Content/MyraBP/BPMyraAbilitySet`
- `Content/MyraBP/GA_Default`
- `Content/Testing/GE_Damage`
- `Content/Testing/BP_GetDamage`

These appear to be example project assets built around the plugin's intended flow.

## Final Advice

The safest way to use Myra successfully is:

1. pick one ASC ownership model and stick to it
2. use `Myra Ability Set` as your main runtime package
3. keep startup attribute initialization in one place
4. bind input manually by gameplay tag
5. use the attribute definition wizard when you need new native attributes
6. document your death-tag flow explicitly, because the base plugin currently separates `GameEvent.Death` and `State.Dead`

If you follow those rules, the plugin gives you a much simpler GAS workflow without forcing you to hand-build all of the usual scaffolding yourself.