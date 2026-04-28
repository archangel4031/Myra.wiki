# Ability System Component

`UMyraAbilitySystemComponent` extends UE's `UAbilitySystemComponent` with:

- Tracked ability set granting and removal.
- Blueprint-friendly attribute change events.
- Tag-based input forwarding for ability activation.
- A guard against duplicate attribute initialization effects.
- Ability info query helpers (cost, cooldown duration, cooldown remaining) queryable by input tag, cooldown GE granted tag, or cooldown GE asset tag.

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

### SetGrantedAbilityLevelByClass

```cpp
UFUNCTION(BlueprintCallable, Category = "Myra|Abilities")
void SetGrantedAbilityLevelByClass(TSubclassOf<UGameplayAbility> AbilityClass, int32 Level);
```

Updates the level of all instances of a specific ability class granted via Myra.

### SetGrantedAbilityLevelByAbilityTag

```cpp
UFUNCTION(BlueprintCallable, Category = "Myra|Abilities")
void SetGrantedAbilityLevelByAbilityTag(FGameplayTag AbilityTag, int32 Level);
```

Updates the level of all granted abilities matching the given tag.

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

## Ability Info Queries

A set of `BlueprintPure` helpers for reading ability cost and cooldown data from outside
the ability itself — designed for driving HUD widgets and ability bars without having to
cast to the ability instance.

All functions are on `UMyraAbilitySystemComponent` and are safe to call from Character,
PlayerState, or any Widget that holds an ASC reference.

---

### Querying by Input Tag

These look up the ability whose spec carries the given input tag
(set via the Ability Set's input tag field), then read its cost or cooldown.

| Function | Returns | Notes |
|---|---|---|
| `GetAbilityCostByInputTag(FGameplayTag)` | `float` | Flat cost magnitude from the ability's Cost GE. Reads the CDO — safe any time after the ability is granted. |
| `GetAbilityCooldownDurationByInputTag(FGameplayTag)` | `float` | Total cooldown duration from the ability's Cooldown GE. Also reads the CDO. |
| `GetAbilityCooldownRemainingByInputTag(FGameplayTag)` | `float` | Seconds left on the active cooldown. Uses the live ability instance when available; falls back to a direct ASC query when the ability has never been activated yet. Returns `0` if not on cooldown. |

**Blueprint usage:**
```
GetMyraAbilitySystemComponent
  → GetAbilityCooldownRemainingByInputTag (InputTag = "Input.Ability.Fire")
```

**C++ usage:**
```cpp
UMyraAbilitySystemComponent* ASC = GetMyraAbilitySystemComponent();
float Cost      = ASC->GetAbilityCostByInputTag(FireTag);
float Duration  = ASC->GetAbilityCooldownDurationByInputTag(FireTag);
float Remaining = ASC->GetAbilityCooldownRemainingByInputTag(FireTag);
```

---

### Querying by Cooldown GE Granted Tag

"Granted tags" are the tags a cooldown Gameplay Effect applies to the **owner** while
it is active. This is the standard GAS cooldown mechanism — the same tags
`GetCooldownTags()` returns on `UMyraGameplayAbility`.

Use these when you know the tag the cooldown GE stamps onto the character
(e.g. `Cooldown.Ability.Fire`).

| Function | Returns | Notes |
|---|---|---|
| `GetCooldownRemainingByGrantedTag(FGameplayTag)` | `float` | Seconds remaining on any active GE that grants this tag to the owner. |
| `GetCooldownRemainingByGrantedTags(FGameplayTagContainer)` | `float` | Same, but matches effects that grant **any** tag in the container. Useful when matching a whole cooldown tag family. |

> **When to use:** If your cooldown GE has `Cooldown.Ability.Fire` in its **Granted Tags**
> container (the tags it applies to the character), use this family.

---

### Querying by Cooldown GE Asset Tag

"Asset tags" live on the **Gameplay Effect class** itself (the Asset Tags container in the
GE details panel). They are not applied to the owner — they identify the effect by type.
These are the same tags carried in `FMyraGEExecutedInfo.EffectTags`.

Use these when you tag your GE for identification but don't want to pollute the character's
tag container with cooldown tags.

| Function | Returns | Notes |
|---|---|---|
| `GetCooldownRemainingByAssetTag(FGameplayTag)` | `float` | Seconds remaining on any active GE whose asset tags contain this tag. |
| `GetCooldownRemainingByAssetTags(FGameplayTagContainer)` | `float` | Same, but matches effects containing **any** tag in the container. |

> **When to use:** If your cooldown GE has `Cooldown.Ability.Fire` in its **Asset Tags**
> container (the GE's own identity tags, not what it grants), use this family.

---

### Choosing the right query

| I know… | Use |
|---|---|
| The input action tag (e.g. `Input.Ability.Fire`) | `GetAbilityCooldown…ByInputTag` |
| The tag the cooldown GE **grants to the character** while active | `GetCooldownRemainingByGrantedTag` |
| The tag on the cooldown GE class itself (Asset Tags) | `GetCooldownRemainingByAssetTag` |

Many setups tag the cooldown GE in **both** containers with the same tag — in that case
any of the three families will work. The granted-tag variant is the most reliable since
it mirrors what the GAS cooldown system checks internally.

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
