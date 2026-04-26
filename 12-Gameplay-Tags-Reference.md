# Gameplay Tags Reference

All Gameplay Tags used internally by Myra are declared as native tags in `MyraNativeGameplayTags.h`. They are registered automatically at module startup — no `GameplayTagsList.ini` editing required.

To use them in C++:

```cpp
#include "Tags/MyraNativeGameplayTags.h"

ASC->AddLooseGameplayTag(MyraGameplayTags::Myra_State_Dead);
```

---

## State Tags

Applied to the ASC to represent the character's current state.

| Tag | C++ Variable | Description |
|---|---|---|
| `Myra.State.Dead` | `MyraGameplayTags::Myra_State_Dead` | Applied when Health reaches zero. Blocks all abilities. |
| `Myra.State.Spawning` | `MyraGameplayTags::Myra_State_Spawning` | Applied while the character is being respawned or initialising. |
| `Myra.State.AbilityActivating` | `MyraGameplayTags::Myra_State_AbilityActivating` | Applied while any ability is actively running. |
| `Myra.State.BlockAllAbilities` | `MyraGameplayTags::Myra_State_BlockAllAbilities` | Generic block tag. Add this to the ASC to prevent all abilities from activating (e.g. during cinematics). |

---

## Event Tags

Sent via `UAbilitySystemBlueprintLibrary::SendGameplayEventToActor`.

| Tag | C++ Variable | Description |
|---|---|---|
| `Myra.GameEvent.Death` | `MyraGameplayTags::Myra_GameEvent_Death` | Fired by `UMyraDefaultAttributeSet::PostGameplayEffectExecute` when Health hits zero. |
| `Myra.GameEvent.FullHeal` | `MyraGameplayTags::Myra_GameEvent_FullHeal` | Fired when healing fully restores Health to MaxHealth. |

---

## Input Tags

Match these against the `InputTag` field in `FMyraAbilitySet_GameplayAbility` entries to bind abilities to input.

| Tag | C++ Variable | Purpose |
|---|---|---|
| `Myra.Input.Ability.Slot1` | `MyraGameplayTags::Myra_Input_Ability_Slot1` | Primary attack / ability slot 1 |
| `Myra.Input.Ability.Slot2` | `MyraGameplayTags::Myra_Input_Ability_Slot2` | Secondary attack / ability slot 2 |
| `Myra.Input.Ability.Slot3` | `MyraGameplayTags::Myra_Input_Ability_Slot3` | Ultimate / ability slot 3 |
| `Myra.Input.Ability.Slot4` | `MyraGameplayTags::Myra_Input_Ability_Slot4` | Ability slot 4 |
| `Myra.Input.Ability.Confirm` | `MyraGameplayTags::Myra_Input_Ability_Confirm` | Confirm an ability target |
| `Myra.Input.Ability.Cancel` | `MyraGameplayTags::Myra_Input_Ability_Cancel` | Cancel an ability mid-execution |

---

## Ability Tags

Generic ability identification tags. Use these in `AbilityTags` or `ActivationOwnedTags` on your ability Blueprints.

### Common

| Tag | C++ Variable |
|---|---|
| `Myra.Ability.Activate` | `MyraGameplayTags::Myra_Ability_Activate` |
| `Myra.Ability.BaseAttack` | `MyraGameplayTags::Myra_Ability_BaseAttack` |
| `Myra.Ability.Move` | `MyraGameplayTags::Myra_Ability_Move` |
| `Myra.Ability.Jump` | `MyraGameplayTags::Myra_Ability_Jump` |
| `Myra.Ability.Interact` | `MyraGameplayTags::Myra_Ability_Interact` |

### FPS / Shooter Genre

| Tag |
|---|
| `Myra.Ability.FPS.FireWeapon` |
| `Myra.Ability.FPS.Reload` |
| `Myra.Ability.FPS.AimDownSight` |
| `Myra.Ability.FPS.Grenade` |

### RPG / Action-RPG Genre

| Tag |
|---|
| `Myra.Ability.RPG.CastSpell` |
| `Myra.Ability.RPG.UseSkill` |
| `Myra.Ability.RPG.UseItem` |
| `Myra.Ability.RPG.Dash` |

### Strategy / RTS / Tower Defense Genre

| Tag |
|---|
| `Myra.Ability.Strategy.Build` |
| `Myra.Ability.Strategy.Recruit` |
| `Myra.Ability.Strategy.Upgrade` |
| `Myra.Ability.Strategy.Select` |

### Platformer / Adventure Genre

| Tag |
|---|
| `Myra.Ability.Platformer.DoubleJump` |
| `Myra.Ability.Platformer.WallRun` |
| `Myra.Ability.Platformer.Glide` |

---

## Adding Your Own Tags

For tags that need to be referenced from C++, add them to `MyraNativeGameplayTags.h/.cpp` following the existing pattern:

```cpp
// In header:
MYRA_API UE_DECLARE_GAMEPLAY_TAG_EXTERN(Myra_Ability_MyCustomAbility);

// In source:
UE_DEFINE_GAMEPLAY_TAG(Myra_Ability_MyCustomAbility, "Myra.Ability.MyCustomAbility");
```

For tags only needed in Blueprints or data assets, use **Edit → Project Settings → Gameplay Tags** instead.
