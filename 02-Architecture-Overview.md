# Architecture Overview

Myra is structured around the same pattern used by Lyra Starter Game, simplified for readability. The diagram below shows how the major classes relate to each other at runtime.

```
┌─────────────────────────────────────────┐
│              Game Mode                  │
│  PlayerStateClass = AMyraPlayerState    │
└────────────────────┬────────────────────┘
                     │ creates
          ┌──────────▼──────────┐
          │   AMyraPlayerState  │  ← ASC lives here (multiplayer)
          │  UMyraAbilitySystem │
          │  Component (ASC)    │
          │  UMyraDefaultAttr   │
          │  Set (Health)       │
          └──────────┬──────────┘
                     │ possessed by
          ┌──────────▼──────────┐
          │    AMyraCharacter   │  ← caches a pointer to the PlayerState ASC
          │                     │
          │  UMyraPawnExtension │ ← applies PawnData, binds input
          │  Component          │
          └─────────────────────┘
```

For **single-player or AI**, the ASC lives directly on `AMyraCharacter` and there is no `AMyraPlayerState` involved:

```
          ┌─────────────────────┐
          │    AMyraCharacter   │  ← owns its own ASC
          │  UMyraAbilitySystem │
          │  Component (ASC)    │
          │  UMyraDefaultAttr   │
          │  Set (Health)       │
          └─────────────────────┘
```

---

## Why the ASC Lives on PlayerState

In multiplayer games the `ACharacter` is destroyed on death and respawned. If the ASC lives on the Character, all cooldown timers, stacks, and active Gameplay Effects are wiped on death. Hosting the ASC on `AMyraPlayerState` keeps everything intact across respawns and pawn swaps.

For single-player or AI characters this is not a concern, so `bUsePlayerStateASC = false` keeps setup simpler.

---

## Data Flow — Ability Grant

```
UMyraAbilitySet (data asset)
  └─► UMyraAbilitySystemComponent::GrantAbilitySet()
        ├─► Instantiate AttributeSet subobjects
        ├─► GiveAbility() for each ability (tagged with InputTag)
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

## Key Classes at a Glance

| Class | Module | Purpose |
|---|---|---|
| `UMyraAbilitySystemComponent` | Myra | Central ASC; tracks granted sets, broadcasts events |
| `AMyraCharacter` | Myra | Base character; supports both ASC locations |
| `AMyraPlayerState` | Myra | Hosts ASC for multiplayer persistence |
| `UMyraPawnExtensionComponent` | Myra | Applies PawnData; binds Enhanced Input |
| `UMyraGameplayAbility` | Myra | Base ability with activation policy & helpers |
| `UMyraAbilitySet` | Myra | Data asset bundling abilities, attribute sets, GEs |
| `UMyraBaseAttributeSet` | Myra | Abstract base for all Myra attribute sets |
| `UMyraDefaultAttributeSet` | Myra | Built-in set: Health, MaxHealth, Damage, Healing |
| `UMyraAttributeDefinition` | Myra | Data asset driving the attribute code generator |
| `UMyraPawnData` | Myra | Generic pawn config: ability sets, init GE, input |
| `UMyraInputConfig` | Myra | Maps Enhanced Input actions to gameplay tags |
| `UMyraInputComponent` | Myra | Thin wrapper around `UEnhancedInputComponent` |
| `UMyraDeveloperSettings` | Myra | Plugin-wide project settings |
| `FMyraAttributeSetGenerator` | MyraEditor | Generates C++ attribute set files |
| `FMyraAttributeSetWizard` | MyraEditor | Slate UI for the generator |
