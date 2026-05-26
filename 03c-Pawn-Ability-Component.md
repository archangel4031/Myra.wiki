# Pawn Ability Component

`UMyraPawnAbilityComponent` is the shared GAS lifecycle component added to every Myra pawn avatar in **beta-4**. It replaces the character-specific init logic that previously lived directly in `AMyraCharacter`, allowing both `AMyraCharacter` and `AMyraPawn` to share exactly the same initialization path.

---

## Responsibilities

- Detecting which ASC to use (PlayerState or pawn-owned) and calling `InitAbilityActorInfo`.
- Granting default ability sets on the server.
- Applying the default attribute initialization effect (dedup-safe via `ApplyInitializationEffectOnce`).
- Binding attribute change delegates (Health value, Death tag, GE executed).
- Notifying the owning avatar through `IMyraPawnAvatarInterface` callbacks.
- Routing the `ModifyDamageBeforeApplication` call to the avatar Blueprint.

---

## Key Properties

| Property | Default | Description |
|---|---|---|
| `bUsePlayerStateASC` | `true` | If true, resolves and uses the PlayerState's ASC. Recommended for multiplayer. |
| `DefaultAbilitySets` | empty | Ability sets granted when `bUsePlayerStateASC = false` and the pawn owns the active ASC. |
| `DefaultAttributeInitEffect` | null | GE applied once on init to set starting attribute values. Only used when the pawn owns the active ASC. |

> **Tip:** When `bUsePlayerStateASC = true`, attribute initialization should be done through `AMyraPlayerState::DefaultAbilitySets` or `UMyraPawnExtensionComponent`'s PawnData, not through `DefaultAttributeInitEffect` on this component.

---

## Lifecycle Hook Methods

`AMyraCharacter` and `AMyraPawn` call these automatically. You only need to call them manually if building a fully custom pawn class.

| Method | Call it from |
|---|---|
| `HandlePawnBeginPlay()` | `BeginPlay()` |
| `HandlePawnPossessed(Controller)` | `PossessedBy()` |
| `HandlePawnUnpossessed()` | `UnPossessed()` |
| `HandlePawnPlayerStateReplicated()` | `OnRep_PlayerState()` |
| `HandlePawnEndPlay()` | `EndPlay()` |

---

## Attribute Convenience Getters

```cpp
float GetHealth() const;
float GetMaxHealth() const;
float GetHealthPercent() const;            // [0..1]
bool  IsAlive() const;
bool  IsAbilitySystemInitialized() const;
bool  IsUsingPlayerStateAbilitySystem() const;

const UMyraDefaultAttributeSet*    GetBaseAttributeSet() const;
UMyraAbilitySystemComponent*       GetMyraAbilitySystemComponent() const;
```

---

## Finding the Component

```cpp
// Static helper — works from C++ or Blueprint
UMyraPawnAbilityComponent* PawnAbilityComp =
    UMyraPawnAbilityComponent::FindPawnAbilityComponent(SomeActor);
```

---

## IMyraPawnAvatarInterface

`UMyraPawnAbilityComponent` communicates back to the owning pawn by casting it to `IMyraPawnAvatarInterface`. Both `AMyraCharacter` and `AMyraPawn` implement this interface. If you build a fully custom pawn class and want to use this component, implement the interface on your pawn.

| Interface Method called by the component | When |
|---|---|
| `HandleMyraAbilitySystemInitialized()` | GAS fully initialized |
| `HandleMyraAbilitySystemUninitialized()` | Avatar cleared / pawn unpossessed |
| `HandleMyraHealthChanged(OldValue, NewValue)` | Health attribute value changed |
| `HandleMyraDeath(Killer)` | `Myra.State.Dead` tag count goes above 0 and Health is 0 |
| `HandleMyraGameplayEffectExecuted(Info)` | Any GE executed on an attribute (server only) |
| `ModifyMyraDamageBeforeApplication(InDamage, OutDamage)` | Before raw damage hits Health |

---

## Initialization Order — Multiplayer (PlayerState ASC)

```
BeginPlay
  └─► HandlePawnBeginPlay()
        └─► (bUsePlayerStateASC) disables OwnedASC replication, waits for PossessedBy

PossessedBy (server)
  └─► HandlePawnPossessed()
        └─► InitAbilitySystemForPlayerState()
              ├─► Resolves PlayerState ASC
              ├─► ASC->InitAbilityActorInfo(PlayerState, Pawn)
              ├─► PlayerState->GrantDefaultAbilitySets()
              ├─► PawnExtensionComponent->HandleAvatarSet()
              └─► FinalizeAbilitySystemInitialization()
                    ├─► ApplyDefaultAttributeInitEffect()
                    ├─► BindAttributeChangeCallbacks()
                    └─► Avatar->HandleMyraAbilitySystemInitialized()

OnRep_PlayerState (client)
  └─► HandlePawnPlayerStateReplicated()
        └─► InitAbilitySystemForPlayerState()
              └─► (same as server path, GrantDefaultAbilitySets skipped on client)
```

## Initialization Order — Single-Player / AI (Owned ASC)

```
BeginPlay
  └─► HandlePawnBeginPlay()
        └─► (!bUsePlayerStateASC) → InitAbilitySystemOwned()
              ├─► ASC->InitAbilityActorInfo(Pawn, Pawn)
              ├─► GrantAbilitySet() for each DefaultAbilitySets entry
              ├─► PawnExtensionComponent->HandleAvatarSet()
              └─► FinalizeAbilitySystemInitialization()
```
