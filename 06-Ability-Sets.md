# Ability Sets

`UMyraAbilitySet` is a **Primary Data Asset** that bundles a related set of abilities, attribute sets, and startup Gameplay Effects into a single asset. Inspired by Lyra's `ULyraAbilitySet`.

---

## Why Use Ability Sets?

- All related grants live in one place — easy to audit and modify.
- You can grant **or remove** an entire feature set at runtime (e.g. equipping a weapon grants weapon-specific abilities; unequipping removes them all).
- You never have to remember to remove individual abilities when a feature is unloaded.

---

## Creating an Ability Set

1. In the Content Browser, right-click → **Myra → New Data Asset → Myra Ability Set**.
2. Name the asset descriptively (e.g. `DA_AbilitySet_Sword`, `DA_AbilitySet_PlayerDefaults`).
3. Fill in the three arrays described below.

---

## Arrays

### Granted Gameplay Abilities — `FMyraAbilitySet_GameplayAbility`

| Field | Type | Description |
|---|---|---|
| `AbilityClass` | `TSubclassOf<UMyraGameplayAbility>` | The ability class to grant. Must be a subclass of `UMyraGameplayAbility`. |
| `AbilityLevel` | `int32` | Starting level for this ability. Default: `1`. |
| `InputTag` | `FGameplayTag` | Gameplay tag used to bind this ability to input. Example: `Myra.Input.Ability.Slot1`. When the player presses the matching input, this ability activates. |

### Granted Attribute Sets — `FMyraAbilitySet_AttributeSet`

| Field | Type | Description |
|---|---|---|
| `AttributeSetClass` | `TSubclassOf<UAttributeSet>` | The AttributeSet class to instantiate and add to the ASC. Myra prevents duplicates — if the class is already present, this entry is skipped. |

### Granted Gameplay Effects — `FMyraAbilitySet_GameplayEffect`

| Field | Type | Description |
|---|---|---|
| `GameplayEffectClass` | `TSubclassOf<UGameplayEffect>` | GE to apply when this set is granted. |
| `EffectLevel` | `float` | Level at which to apply the effect. Default: `1.0`. |
| `bTreatAsAttributeInitializationEffect` | `bool` | Mark `true` if this is your attribute initialisation GE. Myra routes it through a dedup guard so it is never applied twice even if multiple code paths try to init attributes. |

---

## Runtime API

### Granting a Set

The typical path is to add your set to `AMyraPlayerState::DefaultAbilitySets` or `AMyraCharacter::DefaultAbilitySets`. Myra grants them automatically during initialisation.

You can also grant a set at runtime (e.g. when equipping a weapon) by calling:

```cpp
// C++
ASC->GrantAbilitySet(MyAbilitySetAsset, this);

// Blueprint
GetMyraAbilitySystemComponent → GrantAbilitySet (AbilitySet, SourceObject)
```

### Removing a Set

```cpp
// C++
ASC->RemoveAbilitySet(MyAbilitySetAsset);

// Blueprint
GetMyraAbilitySystemComponent → RemoveAbilitySet (AbilitySet)
```

All abilities, attribute sets, and Gameplay Effects that were granted by this set are removed cleanly.

---

## Grant Order

Inside `GiveToAbilitySystem`, Myra always grants in this order:

1. **Attribute Sets** — instantiated first so they exist before any ability reads them.
2. **Gameplay Abilities** — granted after attribute sets are in place.
3. **Gameplay Effects** — applied last, so init effects see the fully populated attribute sets.

---

## Attribute Initialization Dedup Guard

When `bTreatAsAttributeInitializationEffect = true`, Myra calls `ApplyInitializationEffectOnce()` instead of the normal apply path. This prevents the common mistake of applying the same init GE from both the Character and the Ability Set — only the first application goes through; subsequent calls are silently skipped with a log warning.

Use **only one** attribute initialization path per ASC:

- The Character's `DefaultAttributeInitEffect`, **or**
- The PawnData's `DefaultAttributeInitEffect`, **or**
- An AbilitySet entry with `bTreatAsAttributeInitializationEffect = true`.

Mixing paths is safe (the guard prevents double-application), but only one path is needed.
