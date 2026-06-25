# Architecture Overview

Myra is structured around the same pattern used by Lyra Starter Game, simplified for readability. The diagram below shows how the major classes relate to each other at runtime.

## Dual-Pawn Model

Myra provides two avatar base classes that share the same GAS bootstrap logic through `UMyraPawnAbilityComponent`:

- **`AMyraCharacter`** — for human/humanoid avatars (extends `ACharacter`, has a `UCharacterMovementComponent`).
- **`AMyraPawn`** — for non-character avatars such as vehicles, turrets, or drones (extends `APawn`).

Both are thin shells. All GAS lifecycle management (ASC resolution, attribute init, death/respawn, event binding) lives in the shared `UMyraPawnAbilityComponent` so changes only need to be made in one place.

---

## Multiplayer Runtime Diagram

```
┌─────────────────────────────────────────┐
│              Game Mode                  │
│  PlayerStateClass = AMyraPlayerState    │
└────────────────────┬────────────────────┘
                     │ creates
          ┌──────────▼──────────┐
          │  AMyraPlayerState   │  ← ASC lives here (persists across respawns)
          │  UMyraAbilitySystem │
          │  Component (ASC)    │
          │  UMyraDefaultAttr   │
          │  Set (Health)       │
          └──────────┬──────────┘
                     │ possessed by
          ┌──────────▼──────────────────────┐
          │  AMyraCharacter / AMyraPawn     │  ← caches pointer to PlayerState ASC
          │                                 │
          │  UMyraPawnAbilityComponent  ────┼─ resolves & bootstraps the ASC
          │  UMyraPawnExtensionComponent ───┼─ applies PawnData, binds input
          └─────────────────────────────────┘
```

---

## Single-Player / AI Runtime Diagram

For single-player or AI, the ASC lives directly on the pawn and there is no `AMyraPlayerState` involved:

```
          ┌─────────────────────────────────┐
          │  AMyraCharacter / AMyraPawn     │  ← owns its own ASC
          │  UMyraAbilitySystemComponent    │
          │  UMyraDefaultAttributeSet       │
          │                                 │
          │  UMyraPawnAbilityComponent  ────┼─ bootstraps the owned ASC
          │  UMyraPawnExtensionComponent ───┼─ applies PawnData, binds input
          └─────────────────────────────────┘
```

---

## Why the ASC Lives on PlayerState

In multiplayer games the `ACharacter` is destroyed on death and respawned. If the ASC lives on the Character, all cooldown timers, stacks, and active Gameplay Effects are wiped on death. Hosting the ASC on `AMyraPlayerState` keeps everything intact across respawns and pawn swaps.

For single-player or AI characters this is not a concern, so setting `bUsePlayerStateASC = false` on `UMyraPawnAbilityComponent` keeps setup simpler.

---

## Data Flow — Ability Grant

```
UMyraAbilitySet (data asset)
  └─► UMyraAbilitySystemComponent::GrantAbilitySet()
        ├─► Instantiate AttributeSet subobjects (duplicate guard)
        ├─► GiveAbility() for each ability (InputTag stored in DynamicSpecSourceTags)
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

## Data Flow — Death & Respawn

```
UMyraDefaultAttributeSet::PostGameplayEffectExecute()  (server)
  └─► Health reaches 0
        ├─► SendGameplayEventToActor(Myra.GameEvent.Death)
        └─► ASC->AddLooseGameplayTag(Myra.State.Dead)
              └─► UMyraPawnAbilityComponent::HandleDeathTag()
                    └─► IMyraPawnAvatarInterface::HandleMyraDeath()
                          └─► AMyraCharacter::OnDeath (BP overrideable)

Respawn:
  UMyraPawnAbilityComponent::Respawn()
    ├─► ASC->RemoveLooseGameplayTag(Myra.State.Dead)
    └─► ApplyGameplayEffectSpecToSelf(RespawnGameplayEffect)
```

---

## Key Classes at a Glance

| Class | Module | Purpose |
| --- | --- | --- |
| `UMyraAbilitySystemComponent` | Myra | Central ASC; tracks granted sets, broadcasts events |
| `AMyraCharacter` | Myra | Character avatar; thin shell delegating to components |
| `AMyraPawn` | Myra | Generic pawn avatar (vehicles, turrets, etc.); same component structure as `AMyraCharacter` |
| `UMyraPawnAbilityComponent` | Myra | Shared GAS lifecycle (ASC resolution, init, death/respawn) for both pawn types |
| `UMyraPawnExtensionComponent` | Myra | Applies PawnData; binds Enhanced Input |
| `IMyraPawnAvatarInterface` | Myra | Native interface both avatar classes implement; lets shared components notify the pawn without a class dependency |
| `AMyraPlayerState` | Myra | Hosts ASC for multiplayer persistence |
| `UMyraGameplayAbility` | Myra | Base ability with activation policy & typed accessors |
| `UMyraAbilitySet` | Myra | Data asset bundling abilities, attribute sets, and startup GEs |
| `UMyraBaseAttributeSet` | Myra | Abstract base for all Myra attribute sets; routes events to ASC |
| `UMyraDefaultAttributeSet` | Myra | Built-in set: Health, MaxHealth, Damage, Healing |
| `UMyraAttributeDefinition` | Myra | Data asset driving the attribute code generator |
| `UMyraPawnData` | Myra | Generic pawn config: ability sets, init GE, input |
| `UMyraInputConfig` | Myra | Maps Enhanced Input actions to gameplay tags |
| `UMyraInputComponent` | Myra | Thin wrapper around `UEnhancedInputComponent` |
| `UMyraDeveloperSettings` | Myra | Plugin-wide project settings (Edit → Project Settings → Plugins → Myra) |
| `FMyraAttributeSetGenerator` | MyraEditor | Generates C++ attribute set `.h`/`.cpp` files |
| `FMyraAttributeSetWizard` | MyraEditor | Slate UI for the generator (Tools → Myra → Attribute Set Wizard) |
