# Ability System Component (`UMyraAbilitySystemComponent`)

`UMyraAbilitySystemComponent` extends Unreal's `UAbilitySystemComponent` with:

- Duplicate-safe ability set granting and removal
- Blueprint-friendly attribute value queries
- Input tag routing for Enhanced Input
- Ability info queries for UI (cooldowns, costs, granted ability metadata)
- A customisable damage pipeline hook
- Blueprint-assignable attribute change and GE execution delegates

In a multiplayer game, one instance lives on `AMyraPlayerState`. In single-player or AI setups, it lives directly on the pawn.

---

## Ability Set Granting

### `GrantAbilitySet(AbilitySet, SourceObject)`

Grants all abilities, attribute sets, and startup Gameplay Effects defined in a `UMyraAbilitySet` data asset.

- Safe to call multiple times — duplicate sets are silently ignored with a warning.
- **Server-only.** Calling this on a client logs a warning and returns `false`.
- Returns `true` only when this call actually granted the set.

```cpp
// C++
AbilitySystemComponent->GrantAbilitySet(MyAbilitySet, this);

// Blueprint: "Grant Ability Set" node on the ASC
```

### `RemoveAbilitySet(AbilitySet)`

Removes all grants (abilities, attribute sets, effects) that were given by a specific `UMyraAbilitySet`. Useful for weapon equip/unequip patterns.

---

## Granting Individual Abilities with Input Binding

### `GiveAbilityWithInputTag(AbilityClass, Level, InputTag)`

Grants a single ability and registers it with Myra's input routing by storing `InputTag` in the spec's `DynamicSpecSourceTags`.

Use this instead of the built-in **Give Ability** node whenever you want the ability to respond to input via `AbilityInputTagPressed` / `AbilityInputTagReleased` or `ActivateAbilityByTag`.

```cpp
FGameplayAbilitySpecHandle Handle = ASC->GiveAbilityWithInputTag(
    UMyFireAbility::StaticClass(),
    1,
    FGameplayTag::RequestGameplayTag("Myra.Input.Ability.Slot1"));
```

> **Why not the built-in node?** The engine's **Give Ability** node does not populate `DynamicSpecSourceTags`, so Myra's input routing cannot find the ability by tag and activation silently fails.

### `SetAbilityInputTag(SpecHandle, NewInputTag)`

Adds or replaces the input tag on an already-granted ability spec. Use this to fix abilities that were granted via the base engine **Give Ability** node after the fact.

Replaces **all** tags in `DynamicSpecSourceTags` with the new tag. Within Myra, `DynamicSpecSourceTags` is exclusively used for input tags, so this is always safe.

Returns `true` if the spec was found and updated.

### `ClearAbilityInputTag(SpecHandle)`

Removes the input tag from a granted ability spec, disconnecting it from Myra's input routing without revoking the ability itself.

---

## Input Activation

### `AbilityInputTagPressed(InputTag)` (void)

Called by `UMyraInputComponent` on `ETriggerEvent::Started`. Iterates all activatable abilities whose `DynamicSpecSourceTags` contain `InputTag`, calls `AbilitySpecInputPressed` on each, and tries to activate any that are not already active.

> This function returns `void` because Enhanced Input's `BindAction` member-function overload requires a void callback.

### `TryActivateAbilityByInputTag(InputTag)` → `bool`

Same logic as `AbilityInputTagPressed` but returns `true` if at least one ability activated successfully. Use this from Blueprint when you need a result (e.g. in `UMyraInputComponent::ActivateAbilityByTag`).

### `AbilityInputTagReleased(InputTag)` (void)

Called on `ETriggerEvent::Completed` / `ETriggerEvent::Canceled`. Calls `AbilitySpecInputReleased` on all active abilities matching the tag.

---

## Ability Info Queries (for UI)

### `GetGrantedAbilityInfos()` → `TArray<FMyraGrantedAbilityInfo>`

Returns a snapshot of every granted `UMyraGameplayAbility` spec on this ASC. Each `FMyraGrantedAbilityInfo` entry contains:

| Field | Type | Description |
| --- | --- | --- |
| `AbilityCDO` | `UMyraGameplayAbility*` | Class Default Object — cast to your Blueprint subclass to read Icon, Description, etc. |
| `InputTag` | `FGameplayTag` | The tag bound to this ability's input slot. Invalid if no binding. |
| `CooldownEffectClass` | `TSubclassOf<UGameplayEffect>` | The Cooldown GE class; null if no cooldown. |
| `CostEffectClass` | `TSubclassOf<UGameplayEffect>` | The Cost GE class; null if no cost. |
| `CooldownGrantedTags` | `FGameplayTagContainer` | Tags applied to the owner while the cooldown is active. |
| `AbilityLevel` | `int32` | Current granted level. |
| `SpecHandle` | `FGameplayAbilitySpecHandle` | Live handle for further queries. |

Non-Myra abilities (raw `UGameplayAbility` entries, engine internals) are silently skipped.

### `GetGrantedAbilityCDOByInputTag(InputTag)` → `UMyraGameplayAbility*`

Convenience shortcut — returns the CDO of the first granted ability whose input tag matches, or null if not found.

### `GetAbilityCostByInputTag(InputTag)` → `float`

Returns the flat cost magnitude for the ability bound to `InputTag`. Returns `0` if not found or no cost is set.

### `GetAbilityCooldownDurationByInputTag(InputTag)` → `float`

Returns the total cooldown duration for the ability bound to `InputTag`. Returns `0` if not found or no cooldown is set.

### `GetAbilityCooldownRemainingByInputTag(InputTag)` → `float`

Returns seconds remaining on the cooldown for the ability bound to `InputTag`. Returns `0` if not on cooldown.

---

## Cooldown Queries — by Granted Tag

Cooldown GEs typically grant tags to the owner while they are active (e.g. `Ability.Primary.Cooldown`). These queries find active effects using that mechanism.

### `GetCooldownRemainingByGrantedTag(GrantedTag)` → `float`

Returns seconds remaining on any active effect that grants `GrantedTag` to the owner.

### `GetCooldownRemainingByGrantedTags(GrantedTags)` → `float`

Same, but matches effects that grant **any** tag in the container.

---

## Cooldown Queries — by Asset Tag

Asset tags live on the GE class itself and are **not** applied to the owner. They are exposed as `EffectTags` in `FMyraGEExecutedInfo`.

### `GetCooldownRemainingByAssetTag(AssetTag)` → `float`

Returns seconds remaining on any active effect whose asset tags contain `AssetTag`.

### `GetCooldownRemainingByAssetTags(AssetTags)` → `float`

Same, but matches any tag in the container.

---

## Static GE Magnitude Helpers

### `GetCooldownDurationFromGEClass(CooldownGEClass, AbilityLevel)` → `float`

Returns the static cooldown duration baked into a Cooldown GE class CDO. Returns `-1` if the magnitude is dynamic (`SetByCaller` / `AttributeBased`).

### `GetCostMagnitudeFromGEClass(CostGEClass, Attribute, AbilityLevel)` → `float`

Returns the static cost magnitude for a given attribute from a Cost GE class CDO. Returns `-1` if the magnitude is dynamic.

> `-1` is the sentinel for "dynamic magnitude". Always check for it before displaying in UI.

---

## Ability Level Management

### `SetGrantedAbilityLevelByClass(AbilityClass, NewLevel)` → `int32`

Updates the level of every granted ability spec whose class matches (uses `IsA`, so passing a parent class updates derived abilities too). Returns the number of specs updated.

### `SetGrantedAbilityLevelByAbilityTag(AbilityTag, NewLevel)` → `int32`

Same, but matches specs by the ability's asset tag container. Returns the number of specs updated.

---

## Attribute Helpers

### `GetAttributeValue(Attribute)` → `float`

Returns the current value of any attribute by `FGameplayAttribute`. Returns `0` if not found.

### `HasAttribute(Attribute)` → `bool`

Returns `true` if the attribute exists on any attribute set registered with this ASC.

---

## Damage Pipeline Hook

### `ModifyDamageBeforeApplication(InDamage)` → `float` (BlueprintNativeEvent)

Called inside `PostGameplayEffectExecute` after the Damage meta-attribute is consumed but **before** it is applied to Health. Override this in a Blueprint subclass of `UMyraAbilitySystemComponent` to implement custom damage routing (e.g. a Shield that absorbs damage first).

```
Override flow:
  PostGameplayEffectExecute detects Damage attribute
    └─► ModifyDamageBeforeApplication(RawDamage)  ← override here
          └─► Return remainder after Shield absorption
    └─► SetHealth(Health - remainder)
```

The default implementation is a passthrough that returns `InDamage` unchanged.

---

## Events

| Delegate | Signature | When it fires |
| --- | --- | --- |
| `OnAttributeChanged` | `(FGameplayAttribute, float OldValue, float NewValue)` | After any attribute changes (post-replication on clients). Bind UI here. |
| `OnGameplayEffectAttributeExecuted` | `(const FMyraGEExecutedInfo& Info)` | Server-only; fired each time a GE executes on an attribute. Carries full context. |

See [14-Events Reference](https://github.com/archangel4031/Myra/wiki/14-Events-Reference) for full delegate details.
