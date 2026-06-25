# Pawn Ability Component (`UMyraPawnAbilityComponent`)

`UMyraPawnAbilityComponent` is the shared GAS bootstrap and state component used by both `AMyraCharacter` and `AMyraPawn`. It lives on the pawn avatar and is responsible for:

- Resolving which ASC to use (PlayerState ASC or the pawn's own ASC)
- Calling `InitAbilityActorInfo` at the right time on both server and client
- Granting default ability sets and applying attribute init effects
- Binding attribute change callbacks and the death tag listener
- Driving the unified death and respawn pipeline

Neither `AMyraCharacter` nor `AMyraPawn` contain GAS logic directly — they forward their lifecycle events (`BeginPlay`, `PossessedBy`, `OnRep_PlayerState`, `EndPlay`) to this component.

---

## Configuration Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `bUsePlayerStateASC` | `bool` | `true` | If true, the active ASC is taken from `AMyraPlayerState`. Set to `false` for single-player or AI. |
| `DefaultAbilitySets` | `TArray<UMyraAbilitySet*>` | empty | Granted when this pawn initialises its **own** ASC. Ignored when `bUsePlayerStateASC = true`. |
| `DefaultAttributeInitEffect` | `TSubclassOf<UGameplayEffect>` | null | Attribute init GE applied on init when the pawn owns the active ASC. |
| `RespawnGameplayEffect` | `TSubclassOf<UGameplayEffect>` | null | GE applied by `Respawn()` to restore attributes (e.g. full Health). |

---

## ASC Resolution

When `bUsePlayerStateASC = true` (the default for multiplayer), the component:

1. Waits for a valid `AMyraPlayerState` to be available.
2. Calls `ResolvedAbilitySystemComponent = PlayerState->GetMyraAbilitySystemComponent()`.
3. Calls `InitAbilityActorInfo(PlayerState, Pawn)`.
4. On the server, calls `PlayerState->GrantDefaultAbilitySets()`.

When `bUsePlayerStateASC = false` (single-player / AI):

1. Uses the `UMyraAbilitySystemComponent` found directly on the pawn owner.
2. Calls `InitAbilityActorInfo(Pawn, Pawn)`.
3. On the server, grants `DefaultAbilitySets` defined on this component.

In both cases, `FinalizeAbilitySystemInitialization()` applies the attribute init effect and binds all attribute change callbacks.

---

## Lifecycle Hooks

These are called by the owning `AMyraCharacter` or `AMyraPawn` — you should not normally call them yourself.

| Method | Called from | What it does |
| --- | --- | --- |
| `HandlePawnBeginPlay()` | `BeginPlay` | Disables replication on the owned ASC if using PlayerState ASC; runs init for non-PlayerState ASC. |
| `HandlePawnPossessed(Controller)` | `PossessedBy` | Triggers `InitAbilitySystemForPlayerState()` on the server. |
| `HandlePawnUnpossessed()` | `UnPossessed` | Resets the resolved ASC if it was the PlayerState's. |
| `HandlePawnPlayerStateReplicated()` | `OnRep_PlayerState` | Client-side trigger to resolve the PlayerState ASC after replication. |
| `HandlePawnEndPlay()` | `EndPlay` | Clears all ASC callbacks and resets. |

---

## Death & Respawn Pipeline

### Death

Death is triggered automatically when `UMyraDefaultAttributeSet::PostGameplayEffectExecute()` detects Health reaching zero. It:

1. Sends a `Myra.GameEvent.Death` gameplay event to the avatar.
2. Adds the `Myra.State.Dead` loose tag to the ASC (clamped to count 1).

`UMyraPawnAbilityComponent` listens for the `Myra.State.Dead` tag via `RegisterGameplayTagEvent`. When it fires (`NewCount > 0` and health is 0), `HandleDeathTag()`:

1. Calls `HandlePawnUninitialized()` on `UMyraPawnExtensionComponent` (cleans up input and PawnData grants when using PlayerState ASC).
2. Calls `IMyraPawnAvatarInterface::HandleMyraDeath()` → `AMyraCharacter::OnDeath` / `AMyraPawn::OnDeath` (Blueprint overrideable).

### Respawn

Call `UMyraPawnAbilityComponent::Respawn()` from Blueprint or C++ on the server:

```cpp
PawnAbilityComponent->Respawn();
```

This:
1. Removes the `Myra.State.Dead` loose tag from the ASC.
2. Applies `RespawnGameplayEffect` to restore attributes.

> Assign your `RespawnGameplayEffect` in the component's Details panel. It should restore Health (and any other attributes) to their maximum values.

---

## Attribute Accessors

The component exposes convenient typed accessors that forward to the `UMyraDefaultAttributeSet` on the resolved ASC:

```cpp
float GetHealth() const;
float GetMaxHealth() const;
float GetHealthPercent() const;
bool  IsAlive() const;          // GetHealth() > 0.f
```

These are also exposed to Blueprint via `UFUNCTION(BlueprintCallable, BlueprintPure)`.

---

## Finding the Component

```cpp
// From any actor
UMyraPawnAbilityComponent* Comp =
    UMyraPawnAbilityComponent::FindPawnAbilityComponent(SomeActor);

// From inside an ability
UMyraPawnAbilityComponent* Comp = GetMyraPawnAbilityComponent();
```
