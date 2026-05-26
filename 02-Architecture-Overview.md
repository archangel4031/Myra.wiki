# Architecture Overview

Myra is structured around the same pattern used by Lyra Starter Game, simplified for readability. Starting with **beta-4**, both `AMyraCharacter` (skeletal character) and `AMyraPawn` (generic pawn — vehicles, turrets, drones, etc.) are supported through a shared component-based GAS lifecycle.

---

## The Three Core Components

Every Myra pawn avatar owns three components that divide responsibility cleanly:

| Component | Responsibility |
|---|---|
| `UMyraAbilitySystemComponent` | The ASC itself (owned by the pawn, may be unused if PlayerState ASC is active) |
| `UMyraPawnAbilityComponent` | GAS lifecycle: init, possess/unpossess, attribute callbacks, death |
| `UMyraPawnExtensionComponent` | PawnData application and Enhanced Input binding |

---

## Multiplayer — ASC on PlayerState

```
┌─────────────────────────────────────────┐
│              Game Mode                  │
│  PlayerStateClass = AMyraPlayerState    │
└────────────────────┬────────────────────┘
                     │ creates
          ┌──────────▼──────────────────────┐
          │        AMyraPlayerState         │  ← ASC lives here (persists across respawns)
          │  UMyraAbilitySystemComponent    │
          │  UMyraDefaultAttributeSet       │
          └──────────┬──────────────────────┘
                     │ possessed by
          ┌──────────▼──────────────────────┐
          │  AMyraCharacter / AMyraPawn     │  ← avatar; resolves to PlayerState ASC
          │  UMyraPawnAbilityComponent      │  ← calls InitAbilityActorInfo, grants sets
          │  UMyraPawnExtensionComponent    │  ← applies PawnData, binds input
          │  UMyraAbilitySystemComponent    │  ← owned but disabled (SetIsReplicated false)
          └─────────────────────────────────┘
```

`bUsePlayerStateASC = true` (default) on `UMyraPawnAbilityComponent` activates this path.

---

## Single-Player / AI — ASC on the Pawn

```
          ┌─────────────────────────────────┐
          │  AMyraCharacter / AMyraPawn     │  ← owns and uses its own ASC
          │  UMyraAbilitySystemComponent    │
          │  UMyraDefaultAttributeSet       │
          │  UMyraPawnAbilityComponent      │
          │  UMyraPawnExtensionComponent    │
          └─────────────────────────────────┘
```

Set `bUsePlayerStateASC = false` on `UMyraPawnAbilityComponent`.

---

## Why the ASC Lives on PlayerState

In multiplayer games the Character is destroyed on death and respawned. If the ASC lives on the Character, all cooldown timers, stacks, and active Gameplay Effects are wiped on death. Hosting the ASC on `AMyraPlayerState` keeps everything intact across respawns and pawn swaps.

For single-player or AI, set `bUsePlayerStateASC = false` to skip the PlayerState lookup entirely.

---

## Data Flow — GAS Initialization (Multiplayer)

```
AMyraCharacter::PossessedBy()
  └─► UMyraPawnAbilityComponent::HandlePawnPossessed()
        └─► InitAbilitySystemForPlayerState()
              ├─► Resolves PlayerState ASC
              ├─► ASC->InitAbilityActorInfo(PlayerState, Pawn)
              ├─► PlayerState->GrantDefaultAbilitySets()  [server only]
              ├─► PawnExtensionComponent->HandleAvatarSet()
              └─► FinalizeAbilitySystemInitialization()
                    ├─► ApplyDefaultAttributeInitEffect()
                    ├─► BindAttributeChangeCallbacks()
                    └─► IMyraPawnAvatarInterface::HandleMyraAbilitySystemInitialized()
```

---

## Data Flow — Ability Grant

```
UMyraAbilitySet (data asset)
  └─► UMyraAbilitySystemComponent::GrantAbilitySet()
        ├─► Instantiate AttributeSet subobjects (duplicate-safe)
        ├─► GiveAbility() for each ability (tagged with InputTag in DynamicSpecSourceTags)
        └─► ApplyGameplayEffectToSelf() for startup GEs
              └─► ApplyInitializationEffectOnce() for init GEs (dedup guard)
```

---

## Data Flow — Input to Ability Activation

```
Enhanced Input Action (button press)
  └─► UMyraInputComponent::BindAbilityActions()
        └─► UMyraAbilitySystemComponent::AbilityInputTagPressed(InputTag)
              └─► Finds abilities whose DynamicSpecSourceTags contain InputTag
                    └─► TryActivateAbility()
```

---

## Data Flow — Damage

```
GE_Damage applied → PostGameplayEffectExecute on UMyraDefaultAttributeSet
  └─► Reads Damage meta attribute → zeroes it out
        └─► ASC->ModifyDamageBeforeApplication(RawDamage)   [BlueprintNativeEvent]
              ├─► UMyraPawnAbilityComponent::ModifyDamageBeforeApplication()
              │     └─► IMyraPawnAvatarInterface::ModifyMyraDamageBeforeApplication()
              │           (Character/Pawn Blueprint override — e.g. Shield absorption)
              └─► AMyraPlayerState::ModifyDamageBeforeApplication()  [fallback]
                    └─► Remainder applied to Health
                          └─► If Health <= 0 → SendGameplayEvent(Myra.GameEvent.Death)
```

---

## Key Classes at a Glance

| Class | Module | Purpose |
|---|---|---|
| `AMyraPawn` | Myra | Generic non-character pawn base (vehicles, drones, turrets) |
| `AMyraCharacter` | Myra | Skeletal character base; both share the same component set |
| `AMyraPlayerState` | Myra | Hosts the ASC for multiplayer persistence across respawns |
| `IMyraPawnAvatarInterface` | Myra | C++ interface implemented by both AMyraPawn and AMyraCharacter |
| `UMyraPawnAbilityComponent` | Myra | Shared GAS lifecycle: init, possess, death, attribute callbacks |
| `UMyraPawnExtensionComponent` | Myra | PawnData application and Enhanced Input binding |
| `UMyraAbilitySystemComponent` | Myra | Central ASC; tracks granted sets, broadcasts attribute/GE events |
| `UMyraGameplayAbility` | Myra | Base ability with activation policy, cost/cooldown helpers |
| `UMyraAbilitySet` | Myra | Data asset bundling abilities, attribute sets, and startup GEs |
| `UMyraBaseAttributeSet` | Myra | Abstract base for all Myra attribute sets; hooks broadcasts |
| `UMyraDefaultAttributeSet` | Myra | Built-in set: Health, MaxHealth, Damage (meta), Healing (meta) |
| `UMyraAttributeDefinition` | Myra | Data asset driving the attribute code generator |
| `UMyraPawnData` | Myra | Generic pawn config: ability sets, init GE, input mapping |
| `UMyraInputConfig` | Myra | Maps Enhanced Input actions to gameplay tags |
| `UMyraInputComponent` | Myra | Thin wrapper around `UEnhancedInputComponent` |
| `UMyraDeveloperSettings` | Myra | Plugin-wide project settings (replication mode, tags, etc.) |
| `FMyraAttributeSetGenerator` | MyraEditor | Generates C++ attribute set header + source files |
| `FMyraAttributeSetWizard` | MyraEditor | Slate UI that drives the generator |