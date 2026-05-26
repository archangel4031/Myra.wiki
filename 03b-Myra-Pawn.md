# Myra Pawn

`AMyraPawn` is the Myra base class for **non-character pawn avatars** — vehicles, drones, turrets, spaceships, or any `APawn` that does not need the skeletal `ACharacter` hierarchy. It provides the full Myra GAS feature set through the same three-component architecture as `AMyraCharacter`.

---

## When to Use AMyraPawn vs AMyraCharacter

| Use case | Class |
|---|---|
| Bipedal character, creature (needs ACharacter movement, capsule, mesh) | `AMyraCharacter` |
| Vehicle, drone, turret, spaceship (plain APawn is enough) | `AMyraPawn` |

Both classes implement `IMyraPawnAvatarInterface` and carry the identical three-component setup, so all Myra GAS features behave the same way for both.

---

## Components

| Component | Property Name | Purpose |
|---|---|---|
| `UMyraAbilitySystemComponent` | `OwnedAbilitySystemComponent` | Pawn's own ASC. Disabled when using PlayerState ASC. |
| `UMyraPawnAbilityComponent` | `PawnAbilityComponent` | All GAS lifecycle: init, possess, death, attribute callbacks. |
| `UMyraPawnExtensionComponent` | `PawnExtensionComponent` | PawnData application and Enhanced Input binding. |

---

## Setup

1. Reparent your Blueprint to `AMyraPawn`.
2. Assign **Pawn Data** on `PawnExtensionComponent` (ability sets, input config, mapping contexts).
3. Configure **`bUsePlayerStateASC`** on `PawnAbilityComponent`:
   - `true` — ASC lives on `AMyraPlayerState`. Set your Game Mode's PlayerState class.
   - `false` — ASC lives on this pawn. Fine for single-player or AI-controlled actors.
4. If using the pawn-owned ASC, optionally set **`DefaultAbilitySets`** and **`DefaultAttributeInitEffect`** on `PawnAbilityComponent`.
5. Override `OnDeath` to handle death visuals (explosion, despawn, physics, etc.).

---

## Overridable Blueprint Events

| Function | When it fires |
|---|---|
| `OnAbilitySystemInitialized()` | Once GAS init is complete (avatar set, sets granted) |
| `OnDeath(AActor* Killer)` | When `Myra.State.Dead` tag is applied and Health reaches 0 |
| `OnGameplayEffectExecuted(Info)` | Each time any GE executes on an attribute (server only) |
| `ModifyDamageBeforeApplication(InDamage, OutDamage)` | Before raw damage reaches Health — override for a Shield |

---

## Key Properties and Functions

```cpp
float GetHealth() const;
float GetMaxHealth() const;
float GetHealthPercent() const;   // [0..1]
bool  IsAlive() const;
bool  IsDead() const;
bool  IsUsingPlayerStateAbilitySystem() const;

FMyraOnPawnDeath         OnDeathEvent;    // (APawn* DeadPawn, AActor* Killer)
FMyraOnPawnHealthChanged OnHealthChanged; // (APawn* Pawn, float OldValue, float NewValue)
```

---

## Default OnDeath Behaviour

The base `OnDeath_Implementation` in `AMyraPawn`:
- Disables collision on the root `UPrimitiveComponent`.
- Calls `StopMovementImmediately()` and `Deactivate()` on the `UPawnMovementComponent`.

Override it to add explosions, debris, delayed destroy, or any other effect.

---

## C++ Subclass Example

```cpp
UCLASS()
class AMyGame_Drone : public AMyraPawn
{
    GENERATED_BODY()

protected:

    virtual void OnAbilitySystemInitialized() override
    {
        Super::OnAbilitySystemInitialized();
        // Bind custom attribute delegates, activate passive abilities, etc.
    }

    virtual void OnDeath_Implementation(AActor* Killer) override
    {
        Super::OnDeath_Implementation(Killer); // stops movement, disables collision
        // Spawn explosion effect, detach parts, schedule Destroy(), etc.
    }
};
```
