# Ability System Component

`UMyraAbilitySystemComponent` extends UE's `UAbilitySystemComponent` with:

- Tracked ability set granting and removal.
- Blueprint-friendly attribute change events.
- Tag-based input forwarding for ability activation.
- A guard against duplicate attribute initialization effects.

Place it on your `AMyraPlayerState` (multiplayer) or `AMyraCharacter` (single-player/AI). You should not need to create it manually — Myra's character and player state classes create it for you.

---

## Ability Set API

### GrantAbilitySet

```cpp
UFUNCTION(BlueprintCallable, Category = "Myra|Abilities")
void GrantAbilitySet(UMyraAbilitySet* AbilitySet, UObject* SourceObject = nullptr);
```

Grants all abilities, attribute sets, and startup Gameplay Effects defined in `AbilitySet`. Safe to call multiple times — duplicate sets are silently ignored. Call this server-side only (abilities replicate automatically).

### RemoveAbilitySet

```cpp
UFUNCTION(BlueprintCallable, Category = "Myra|Abilities")
void RemoveAbilitySet(UMyraAbilitySet* AbilitySet);
```

Removes everything that was granted by a specific `UMyraAbilitySet`. Use this to un-equip a weapon set at runtime, for example.

This feature can be used to grant and remove ability set on weapon equipment or removal etc.

---

## Attribute Helpers

| Function | Description |
|---|---|
| `GetAttributeValue(FGameplayAttribute)` | Returns the current float value of any attribute. |
| `HasAttribute(FGameplayAttribute)` | Returns `true` if the attribute exists on this ASC. |
| `HasAttributeSetOfClass(TSubclassOf<UAttributeSet>)` | Returns `true` if an instance of that exact class is present. |

---

## Effect Helpers

| Function | Description |
|---|---|
| `ApplyEffectToSelf(TSubclassOf<UGameplayEffect>, float Level)` | Applies a GE to self. Blueprint-friendly wrapper — no handle management needed. |
| `ApplyInitializationEffectOnce(...)` | Applies a GE exactly once per ASC, guarding against duplicate attribute initialization from multiple code paths (Character, PawnData, AbilitySet). |
| `RemoveTrackedGameplayEffect(FActiveGameplayEffectHandle)` | Removes a tracked effect and releases any init-effect tracking attached to it. |

---

## Input Forwarding

These functions forward input events to matching abilities. Call them from your Enhanced Input bindings (through `UMyraPawnExtensionComponent` — which does this automatically — or manually).

| Function | Description |
|---|---|
| `AbilityInputTagPressed(FGameplayTag)` | Forwards a press to all abilities tagged with `InputTag`. Activates them if they are in `OnInputTriggered` mode. |
| `AbilityInputTagReleased(FGameplayTag)` | Forwards a release to any currently active abilities with that tag. |

---

## Events (BlueprintAssignable)

### OnAttributeChanged

```
Delegate: FMyraAttributeChangedDelegate
Params:   FGameplayAttribute Attribute, float OldValue, float NewValue
```

Fires whenever **any attribute** on this ASC changes, including after replication on clients. This is the correct signal to update health bars, mana bars, and other UI elements.

### OnGameplayEffectAttributeExecuted

```
Delegate: FMyraGEExecutedDelegate
Params:   const FMyraGEExecutedInfo& Info
```

Fires on the **server** each time a Gameplay Effect executes on an attribute. Carries the full execution context. Use this for server-side game logic reactions (e.g., detecting damage type from tags, spawning VFX via RPCs). **Do not drive client UI from this delegate** — use `OnAttributeChanged` instead.

---

## FMyraGEExecutedInfo

The payload delivered by `OnGameplayEffectAttributeExecuted`:

| Field | Type | Description |
|---|---|---|
| `Attribute` | `FGameplayAttribute` | Which attribute the GE targeted |
| `NewValue` | `float` | Attribute value after processing. Note: meta attributes (Damage, Healing) are zeroed out after conversion — use `Magnitude` for those. |
| `Magnitude` | `float` | Raw magnitude the GE applied. Always meaningful. |
| `Instigator` | `AActor*` | Actor whose ASC sourced the effect (e.g. the attacker). |
| `EffectCauser` | `AActor*` | Physical actor that caused the hit (e.g. projectile). May equal `Instigator`. |
| `EffectTags` | `FGameplayTagContainer` | Asset tags defined on the Gameplay Effect class. Use these to identify effect type without hard-coding attribute names. |

---

## Internal Details

The ASC tracks granted sets in three internal maps keyed by `UMyraAbilitySet*`:

- `GrantedAbilityHandles` — `FGameplayAbilitySpecHandle` arrays per set
- `GrantedEffectHandles` — `FActiveGameplayEffectHandle` arrays per set
- `GrantedAttributeSetHandles` — weak pointers to spawned `UAttributeSet` instances per set

These are used by `RemoveAbilitySet()` to cleanly tear down everything a set granted.
