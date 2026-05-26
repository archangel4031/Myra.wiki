# Myra Character

`AMyraCharacter` is the Myra base class for **skeletal character avatars** — bipeds, creatures, or anything that extends `ACharacter`. For non-character pawns (vehicles, turrets, drones) see [03b-Myra-Pawn](03b-Myra-Pawn).

Both `AMyraCharacter` and `AMyraPawn` implement `IMyraPawnAvatarInterface` and own the same three-component setup, so the GAS lifecycle is identical for both.

---

## Components

Every `AMyraCharacter` is created with three components in its constructor:

| Component | Property Name | Purpose |
|---|---|---|
| `UMyraAbilitySystemComponent` | `OwnedAbilitySystemComponent` | The pawn's own ASC. Disabled (non-replicated) when using PlayerState ASC. |
| `UMyraPawnAbilityComponent` | `PawnAbilityComponent` | Handles all GAS lifecycle events: init, possess, unpossess, death, attribute callbacks. |
| `UMyraPawnExtensionComponent` | `PawnExtensionComponent` | Applies `PawnData`, binds Enhanced Input ability actions. |

---

## Resolving the Active ASC

The active ASC at runtime is always accessed through `UMyraPawnAbilityComponent::GetMyraAbilitySystemComponent()`. Do **not** use `OwnedAbilitySystemComponent` directly — it may not be the active ASC when `bUsePlayerStateASC = true`.

```cpp
// Preferred — works regardless of ASC location
UMyraAbilitySystemComponent* ASC = Character->GetMyraAbilitySystemComponent();
```

---

## Overridable Blueprint Events

| Function | When it fires |
|---|---|
| `OnAbilitySystemInitialized()` | Once GAS init is complete (avatar set, sets granted) |
| `OnDeath(AActor* Killer)` | When `Myra.State.Dead` tag is applied and Health reaches 0 |
| `OnGameplayEffectExecuted(Info)` | Each time any GE executes on an attribute (server only) |
| `ModifyDamageBeforeApplication(InDamage, OutDamage)` | Before raw damage is applied to Health — override to add a Shield |

### Damage Routing with a Shield (Blueprint example)

Override `ModifyDamageBeforeApplication` in your Character Blueprint:

1. Read your Shield attribute value.
2. Calculate the absorbed amount: `min(Shield, InDamage)`.
3. Reduce Shield by that amount via a GE or `SetAttributeValue`.
4. Set `OutDamage = InDamage - Absorbed` and return `true`.

Return `false` (or do not override) to let the full damage hit Health.

---

## Key Properties and Functions

```cpp
// Health helpers — delegates through PawnAbilityComponent to DefaultAttributeSet
float GetHealth() const;
float GetMaxHealth() const;
float GetHealthPercent() const;   // [0..1], suitable for health bar UI
bool  IsAlive() const;
bool  IsDead() const;
bool  IsUsingPlayerStateAbilitySystem() const;

// Bindable delegates
FMyraOnPawnDeath         OnDeathEvent;       // Signature: (APawn* DeadPawn, AActor* Killer)
FMyraOnPawnHealthChanged OnHealthChanged;    // Signature: (APawn* Pawn, float OldValue, float NewValue)
```

---

## Blueprint Subclass Checklist

1. Reparent your character Blueprint to `AMyraCharacter` (or a C++ subclass of it).
2. Set **Pawn Data** on `PawnExtensionComponent` — this assigns ability sets, input config, and mapping contexts.
3. Configure **`bUsePlayerStateASC`** on `PawnAbilityComponent`:
   - `true` (default) — ASC lives on `AMyraPlayerState`. Set your Game Mode's PlayerState class to `AMyraPlayerState` or a subclass.
   - `false` — ASC lives on this character. Simpler, fine for single-player or AI.
4. If using the pawn-owned ASC, optionally populate **`DefaultAbilitySets`** and **`DefaultAttributeInitEffect`** on `PawnAbilityComponent`.
5. Override `OnDeath` to trigger a death animation, ragdoll, or destruction sequence.

---

## C++ Subclass Minimal Example

```cpp
UCLASS()
class AMyGame_Character : public AMyraCharacter
{
    GENERATED_BODY()

protected:

    virtual void OnAbilitySystemInitialized() override
    {
        Super::OnAbilitySystemInitialized();
        // Bind additional attribute delegates here if needed
    }

    virtual void OnDeath_Implementation(AActor* Killer) override
    {
        Super::OnDeath_Implementation(Killer); // disables capsule collision + movement
        // Play death montage, schedule Destroy(), etc.
    }
};
```

---

## Default OnDeath Behaviour

The base `OnDeath_Implementation` in `AMyraCharacter`:
- Disables the capsule component's collision.
- Calls `DisableMovement()` and `StopMovementImmediately()` on the `CharacterMovementComponent`.

Override it to add anything on top (ragdoll physics, dissolve material, delayed destroy).