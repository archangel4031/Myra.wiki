# 06 - Creating Abilities

This page covers how to create gameplay abilities using Myra's `MyraGameplayAbility` base class.

---

## Overview

Abilities are the core of GAS-driven gameplay. They represent anything a character can **actively do**: attacking, dashing, healing, casting spells, etc.

Myra provides `MyraGameplayAbility`, a base class that adds:
- Activation policies (input-driven, manual, etc.)
- Convenience functions for accessing the Character and ASC
- Cost and cooldown helpers
- Tag-based activation requirements

---

## Step 1: Create an Ability Blueprint

1. In the Content Browser, right-click → **Blueprint Class**
2. Search for and select `MyraGameplayAbility` as the parent class
3. Name it using the `GA_` prefix (e.g., `GA_Fireball`, `GA_Dash`, `GA_Heal`)
4. Double-click to open the Blueprint

---

## Step 2: Understand Activation Policies

In the **Class Defaults** or **Details** panel, find the **Activation Policy** setting:

| Policy | Behavior | Use Case |
|--------|----------|----------|
| `OnInputTriggered` | Activates when input is **pressed** | Most attacks, spells, dashes |
| `OnInputHeld` | Activates while input is **held** | Charge attacks, sustained abilities |
| `OnInputReleased` | Activates when input is **released** | Throw mechanics, charged shots |
| `Manual` | Requires explicit `ActivateAbility` call | AI abilities, triggered effects |

### Setting Activation Policy

```
Class Defaults
  └── Activation Policy: OnInputTriggered
```

---

## Step 3: Configure Ability Tags

Tags control when an ability can activate and what state it represents.

### Key Tags

| Tag Property | Purpose | Example |
|--------------|---------|---------|
| **Activation Owned Tag** | Tag added to owner while ability is active | `Myra.Ability.Fireball` |
| **Activation Required Tags** | Tags the owner **must have** to activate | None for basic abilities |
| **Activation Blocked Tags** | Tags that **prevent** activation | `Myra.Status.Dead`, `Myra.Status.Stunned` |
| **Activation Required Tags (Source)** | Tags the source must have | Rarely used |
| **Activation Required Tags (Target)** | Tags the target must have | For target-dependent abilities |

### Example Configuration

```
Activation Owned Tag: Myra.Ability.Fireball
Activation Blocked Tags:
  - Myra.Status.Dead
  - Myra.Status.Stunned
  - Myra.Cooldown.Fireball
```

> **Tip**: Use blocked tags to prevent activation during cooldowns, stuns, or death.

---

## Step 4: Set Up Costs and Cooldowns

### Costs

Costs are handled via **Gameplay Effects** applied when the ability activates.

**To add a cost**:

1. Create a **GameplayEffect** Blueprint (e.g., `GE_FireballCost`)
2. Add a modifier for `Mana` with a negative value (e.g., `-25`)
3. In your ability Blueprint, call `ApplyCost(GE_FireballCost)` during activation

### Cooldowns

Cooldowns prevent an ability from being used too frequently.

**To add a cooldown**:

1. Create a **GameplayEffect** Blueprint (e.g., `GE_FireballCooldown`)
2. Set **Duration** to desired cooldown time (e.g., `2.0` seconds)
3. Add a **Cooldown Tag** (e.g., `Myra.Cooldown.Fireball`)
4. In your ability Blueprint, call `ApplyCooldown(GE_FireballCooldown)`

**Blocking Activation During Cooldown**:

Add the cooldown tag to **Activation Blocked Tags** (see above).

---

## Step 5: Write Ability Logic

Open the **Event Graph** in your ability Blueprint.

### Override ActivateAbility

The main entry point for your ability:

```
Event: ActivateAbility
  └── (Your ability logic here)
  └── Call Super::ActivateAbility (if needed)
```

### Example: Simple Fireball Ability

```
ActivateAbility
  └── Get Avatar (Character)
  └── Get Actor Forward Vector
  └── Spawn Actor: BP_FireballProjectile
        └── Set Location: Character location + forward offset
        └── Set Rotation: From forward vector
  └── Apply Cooldown: GE_FireballCooldown
  └── Apply Cost: GE_FireballCost
  └── End Ability
```

### Example: Instant Damage Ability

```
ActivateAbility
  └── Get Avatar (Character)
  └── Get ASC
  └── Make Gameplay Effect Spec Handle: GE_InstantDamage
        └── Set magnitude: 50.0
  └── Apply Gamepplay Effect Spec to Target (enemy ASC)
  └── End Ability
```

---

## Step 6: Use Convenience Functions

MyraGameplayAbility provides helper functions:

| Function | Returns | Use Case |
|----------|---------|----------|
| `Get Myra Character` | Character reference | Access your character Blueprint |
| `Get Ability System Component` | ASC reference | Read attributes, apply effects |
| `Get Avatar` | Actor reference | Get the pawn/avatar executing the ability |
| `Get Ability Level` | Integer | For level-scaled abilities |
| `Get Duration` | Float | For duration-based abilities |
| `Get Cooldown Time Remaining` | Float | UI cooldown displays |

### Example: Accessing Character

```
ActivateAbility
  └── Get Myra Character
  └── Call Character-specific function (e.g., PlayMontage)
```

---

## Step 7: End the Ability

**Always end your ability** when logic is complete:

```
(End of ability logic)
  └── Call EndAbility
```

### Ending with Result

```
EndAbility with Result:
  - Succeeded: Ability completed successfully
  - Canceled: Ability was interrupted
  - Failed: Ability encountered an error
```

---

## Canceling Abilities

Some abilities should be cancelable (e.g., casting interrupted by stun).

### Manual Cancellation

```
(Custom event or external trigger)
  └── Call CancelAbility
```

### Automatic Cancellation via Tags

If a tag in **Activation Blocked Tags** is added to the ASC while the ability is active, GAS can cancel it automatically (depending on your configuration).

---

## Best Practices

✅ **Do**:
- Use clear, descriptive names (`GA_Fireball`, not `GA_Ability1`)
- Always call `EndAbility` when done
- Use tags to block activation during cooldowns/death
- Keep ability logic modular
- Test costs and cooldowns thoroughly
- Use `Is Server?` checks for server-only logic

❌ **Don't**:
- Forget to end the ability (causes hangs)
- Apply costs before checking if ability can activate
- Hardcode values; use Data Assets or curves
- Mix client and server logic without replication awareness
- Create overly complex abilities; break them into smaller ones

---

## Ability Examples

### Simple Melee Attack

```
GA_MeleeAttack
  └── Activation: OnInputTriggered
  └── Cost: 10 Stamina
  └── Cooldown: 0.5s
  └── Logic:
        └── Play Attack Montage
        └── Spawn damage effect at end of montage
        └── End Ability
```

### Channeling Heal

```
GA_ChannelHeal
  └── Activation: OnInputHeld
  └── Cost: 5 Mana per second
  └── Cooldown: 3s
  └── Logic:
        └── While held, apply healing over time
        └── If released early, stop healing
        └── End Ability
```

### Dash Ability

```
GA_Dash
  └── Activation: OnInputTriggered
  └── Cost: 20 Stamina
  └── Cooldown: 1.5s
  └── Blocked Tags: Myra.Status.Stunned
  └── Logic:
        └── Launch character forward
        └── Apply brief invulnerability tag
        └── End Ability
```

---

## Next Steps

- 📦 [Creating an Ability Set](07-Creating-Ability-Set)
- 🎯 [Binding Input to Abilities](09-Binding-Input-to-Abilities)
- 💥 [Creating Damage and Healing Effects](11-Creating-Damage-Healing-Effects)
