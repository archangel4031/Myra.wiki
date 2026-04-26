# Attribute System

Myra uses a layered attribute set hierarchy. All sets inherit from `UMyraBaseAttributeSet`, which handles event broadcasting to the ASC. Project-specific sets are generated with the editor wizard (see [Attribute Set Generator](Attribute-Set-Generator)).

---

## Class Hierarchy

```
UAttributeSet  (Engine)
  └─ UMyraBaseAttributeSet  (Abstract — shared broadcast logic)
       ├─ UMyraDefaultAttributeSet  (Built-in: Health, MaxHealth, Damage, Healing)
       └─ UMyraRPGAttributeSet   (Example generated set)
       └─ <Your generated sets>
```

**Note:** The `UMyraRPGAttributeSet` will be removed in the future and will only be availabe as a Data Asset. You will need to compile and generate it manually.

---

## UMyraBaseAttributeSet

Abstract base that all Myra attribute sets inherit from. It does not declare any gameplay attributes itself — its role is to implement the two key virtual functions and broadcast events to the owning ASC:

| Virtual Override | What it does |
|---|---|
| `PostGameplayEffectExecute` | Called after a GE is applied. Broadcasts `FMyraGEExecutedInfo` to `UMyraAbilitySystemComponent::OnGameplayEffectAttributeExecuted`. |
| `PostAttributeChange` | Called after any attribute value changes. Broadcasts `FMyraAttributeChangedDelegate` to `UMyraAbilitySystemComponent::OnAttributeChanged`. |

Any attribute set you generate (or write manually) should inherit from `UMyraBaseAttributeSet` so it gets these broadcasts for free.

---

## UMyraDefaultAttributeSet

The built-in attribute set. An instance is created automatically on both `AMyraPlayerState` and `AMyraCharacter` (for the character-owned ASC). You should never need to create it manually.

### Attributes

| Attribute | Replicated | Description |
|---|---|---|
| `Health` | ✅ (`OnRep_Health`) | Current Health. Clamped to `[0, MaxHealth]`. |
| `MaxHealth` | ✅ (`OnRep_MaxHealth`) | Maximum possible Health. |
| `Damage` | ❌ (Meta) | Transient meta attribute. Apply a GE that sets `Damage` — `PostGameplayEffectExecute` converts it to health loss then resets it to zero. |
| `Healing` | ❌ (Meta) | Transient meta attribute. Works the same way as `Damage` but adds Health. |

### Meta Attributes Explained

Meta attributes like `Damage` and `Healing` are never replicated and are always reset to `0` after being processed. The workflow is:

1. Create a Gameplay Effect that **Adds** a value to `Damage` (e.g. `+50`).
2. Apply that GE to the target's ASC.
3. `PostGameplayEffectExecute` on `UMyraDefaultAttributeSet` reads the Damage value, subtracts it from `Health` (clamped to `MaxHealth`), then resets `Damage` to `0`.
4. The `Health` change replicates and `OnAttributeChanged` fires on all clients.

---

## Adding Custom Attributes

The recommended workflow is to use the **Attribute Set Generator** wizard rather than writing C++ manually. See [Attribute Set Generator](Attribute-Set-Generator).

If you prefer to write the C++ yourself:

1. Create a new class inheriting from `UMyraBaseAttributeSet`.
2. Declare attributes using the `ATTRIBUTE_ACCESSORS` macro provided by Myra:

```cpp
#include "AbilitySystem/MyraBaseAttributeSet.h"

UCLASS()
class MYGAME_API UMyStaminaSet : public UMyraBaseAttributeSet
{
    GENERATED_BODY()
public:
    UPROPERTY(BlueprintReadOnly, ReplicatedUsing = OnRep_Stamina)
    FGameplayAttributeData Stamina;
    ATTRIBUTE_ACCESSORS(UMyStaminaSet, Stamina)

    UPROPERTY(BlueprintReadOnly, ReplicatedUsing = OnRep_MaxStamina)
    FGameplayAttributeData MaxStamina;
    ATTRIBUTE_ACCESSORS(UMyStaminaSet, MaxStamina)

protected:
    UFUNCTION() void OnRep_Stamina(const FGameplayAttributeData& OldValue);
    UFUNCTION() void OnRep_MaxStamina(const FGameplayAttributeData& OldValue);
};
```

3. Add the set's class to a `UMyraAbilitySet` asset's **Granted Attribute Sets** array.
4. Compile and use the set.

---

## ATTRIBUTE_ACCESSORS Macro

Myra re-exports the standard GAS accessor macro. For each attribute `X` on class `C`, `ATTRIBUTE_ACCESSORS(C, X)` generates:

| Generated Member | Description |
|---|---|
| `GetXAttribute()` | Static `FGameplayAttribute` accessor (for effect modifiers) |
| `GetX()` | Returns current `float` value |
| `SetX(float)` | Sets the value directly |
| `InitX(float)` | Initialises the value (used in init GEs) |

---

## Attribute Initialization

Use a single **Instant Gameplay Effect** with **Override** modifiers to set starting values. Reference it from one of:

- `AMyraCharacter::DefaultAttributeInitEffect`
- `UMyraPawnData::DefaultAttributeInitEffect`
- A `UMyraAbilitySet` entry with `bTreatAsAttributeInitializationEffect = true`

> Use **only one** initialization path. Myra's dedup guard prevents double-application, but having multiple paths is confusing.
