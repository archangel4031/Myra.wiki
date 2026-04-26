# Gameplay Abilities

`UMyraGameplayAbility` is the base class for all abilities in Myra. Inherit from it instead of `UGameplayAbility` directly.

---

## Creating an Ability

1. In the Content Browser, right-click → **Blueprint Class** → search for `MyraGameplayAbility`.
2. Name the Blueprint (e.g. `GA_FireballSpell`, `GA_Dash`).
3. Override `ActivateAbility` to implement your logic.
4. Add the ability class to a `UMyraAbilitySet` asset.

---

## Activation Policy

The `ActivationPolicy` property controls *when* the ability activates automatically:

| Policy | Enum Value | Behaviour |
|---|---|---|
| On Input Triggered | `EMyraAbilityActivationPolicy::OnInputTriggered` | Player presses the bound input action (default for most abilities). |
| On Granted | `EMyraAbilityActivationPolicy::OnGranted` | Activates immediately when the ability is given to the ASC. Use for persistent passive effects. |
| On Spawn | `EMyraAbilityActivationPolicy::OnSpawn` | Activates each time the owning actor spawns or respawns. |

---

## Typed Accessors

Avoid casting inside every ability — these are already provided:

| Function | Returns | Notes |
|---|---|---|
| `GetMyraCharacter()` | `AMyraCharacter*` | The owning character. Returns `null` if the owner is not a Myra character. The return value also acts as an execution pin (`ExpandBoolAsExecs`). |
| `GetMyraAbilitySystemComponent()` | `UMyraAbilitySystemComponent*` | The owning ASC. |

---

## Cost & Cooldown Info (for UI)

These helpers let you display cost and cooldown information in UI without writing custom code each time:

| Function | Returns | Notes |
|---|---|---|
| `GetAbilityCostAmount()` | `float` | Reads the first non-zero modifier on the `CostGameplayEffect`. Returns `0` if no cost GE is set. |
| `GetAbilityCooldownDuration()` | `float` | Total cooldown duration from the `CooldownGameplayEffect`. Returns `0` if no cooldown GE is set. |
| `GetAbilityCooldownTimeRemaining()` | `float` | Live remaining cooldown seconds. Returns `0` when not on cooldown. |

---

## Animation Helpers

```cpp
UFUNCTION(BlueprintCallable, Category = "Myra|Ability|Animation")
void PlayAbilityMontage(UAnimMontage* Montage, float PlayRate = 1.f, FName StartSection = NAME_None);
```

Convenience wrapper around the built-in `PlayMontageAndWait` Ability Task. Call this inside `ActivateAbility` from Blueprint to play and wait for a montage.

---

## Block Tags

The `AdditionalBlockTags` property (`FGameplayTagContainer`) lists gameplay tags that block this ability when present on the owner. These are mirrored from `BlockAbilitiesWithTag` for easier designer access in the Details panel.

---

## CanActivateAbility

Myra overrides `CanActivateAbility` to check:

- Standard GAS checks (costs, cooldowns, tags).
- The `Myra.State.Dead` tag — all abilities are blocked when the character is dead.
- The `Myra.State.BlockAllAbilities` tag.

You can extend this check further in your own ability subclasses.

---

## Example: Simple Damage Ability (Blueprint outline)

```
Event ActivateAbility
  → GetMyraCharacter (check not null)
  → PlayAbilityMontage (MontageToPlay)
  → Wait for Montage Notify "ApplyDamage"
     → ApplyGameplayEffectToTarget (GE_Damage, Target)
  → End Ability
```
