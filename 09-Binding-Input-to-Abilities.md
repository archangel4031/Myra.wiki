# 09 - Binding Input to Abilities

This page covers how to bind player input to abilities using Myra's AbilitySet system.

---

## Overview

Myra handles input binding through the **AbilitySet** system. When you grant an AbilitySet, it automatically:

1. Registers the abilities with the ASC
2. Associates input actions with those abilities
3. Triggers ability activation when input is received

---

## Input System Requirements

### Enhanced Input (Recommended)

UE5 uses the **Enhanced Input** system by default.

**Required Setup**:

| Component | Purpose |
|-----------|---------|
| **Input Actions (IA_*)** | Define individual inputs (e.g., `IA_Fireball`, `IA_Jump`) |
| **Input Mapping Contexts (IMC_*)** | Group input actions and map them to keys |
| **Player Input** | Component that processes input on the player's behalf |

---

## Step 1: Create Input Actions

1. In the Content Browser, right-click → **Input > Input Action**
2. Name it using the `IA_` prefix (e.g., `IA_Fireball`, `IA_Dash`)
3. Open the Input Action asset
4. Configure the action type:

| Type | Use Case |
|------|----------|
| **Digital** | Button press (on/off) |
| **Analog** | Axis input (hold duration, intensity) |
| **Chorded** | Combination of keys |

### Example: Fireball Input Action

```
IA_Fireball
  └── Triggers
        └── Pressed → Digital (on/off)
```

---

## Step 2: Create Input Mapping Context

1. In the Content Browser, right-click → **Input > Input Mapping Context**
2. Name it (e.g., `IMC_Player`, `IMC_DefaultPlayer`)
3. Open the Input Mapping Context
4. Add mappings for each input action:

| Mapping | Key | Modifiers |
|---------|-----|-----------|
| `IA_Fireball` | Left Mouse Button | None |
| `IA_Dash` | Left Shift | None |
| `IA_Jump` | Spacebar | None |

### Example: Player IMC

```
IMC_Player
  ├── IA_Fireball → Left Mouse Button
  ├── IA_Dash → Left Shift
  ├── IA_Jump → Spacebar
  ├── IA_MeleeAttack → Right Mouse Button
  └── IA_Block → Middle Mouse Button
```

---

## Step 3: Add Input Mapping Context to Player

### Via PlayerController

1. Open your **PlayerController** Blueprint
2. In **Event BeginPlay**:

```
Event BeginPlay
  └── Add Input Mapping Context
        └── Context: IMC_Player
        └── Priority: 0
```

### Via Enhanced Input Player Component

If using the Enhanced Input Player Component:

```
Event PlayerTick
  └── (Input is automatically processed)
```

---

## Step 4: Configure Abilities in AbilitySet

In your **MyraAbilitySet** Data Asset, link input actions to abilities:

### Granted Abilities Configuration

```
Granted Abilities [
  {
    Ability Class: GA_Fireball
    Input Action: IA_Fireball          ← Link to input action
    Ability Level: 1
    Activation Tags: Myra.Ability.Fireball
  },
  {
    Ability Class: GA_Dash
    Input Action: IA_Dash
    Ability Level: 1
    Activation Tags: Myra.Ability.Dash
  }
]
```

> **Important**: The **Input Action** field tells Myra which input triggers the ability.

---

## Step 5: Set Ability Activation Policy

In each **Ability Blueprint**, set the activation policy:

```
Class Defaults
  └── Activation Policy: OnInputTriggered
```

| Policy | When It Fires |
|--------|---------------|
| `OnInputTriggered` | When input is **pressed** |
| `OnInputHeld` | While input is **held** |
| `OnInputReleased` | When input is **released** |
| `Manual` | Only when explicitly activated in code |

---

## Step 6: Grant the AbilitySet

Once the AbilitySet is granted (see [Granting the Ability Set](08-Granting-Ability-Set)), the input bindings are automatically registered:

```
Grant Ability Set(DA_AbilitySet_PlayerCombat)
  └── Abilities are granted
  └── Input actions are bound to abilities
  └── Player can now activate abilities with input
```

---

## Complete Flow

```
Player presses Left Mouse Button
  └── Enhanced Input system detects press
  └── Input Action: IA_Fireball is triggered
  └── ASC receives input event
  └── Checks: Can ability activate?
        ├── Off cooldown?
        ├── Has enough mana?
        ├── Not blocked by tags?
  └── If yes → Activate GA_Fireball
  └── If no → Ignore input (or play feedback)
```

---

## Testing Input Bindings

### Play In Editor (PIE)

1. Press **Play** in the editor
2. Press the bound key
3. Check if ability activates

### Debug Input

Print input events:

```
Input Triggered (IA_Fireball)
  └── Print String: "Fireball input received"
```

### Debug Ability Activation

In the ability Blueprint:

```
ActivateAbility
  └── Print String: "Fireball ability activated"
```

---

## Common Input Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Ability not responding | Input action not bound | Check IMC is added to PlayerController |
| Works in SP but not MP | Input only on client | Ensure ability activation replicates to server |
| Multiple abilities on same key | Input mapping conflict | Use different keys or chorded inputs |
| Input not detected | IMC not added | Add IMC in PlayerController BeginPlay |
| Ability activates twice | Double binding | Check for duplicate input mappings |

---

## Advanced: Chorded Inputs

For combinations (e.g., `Ctrl + Fireball`):

1. Open **Input Action** asset
2. Add a **Chord** trigger:

```
IA_Fireball_Charged
  └── Triggers
        └── Pressed (while Left Ctrl is held) → Digital
```

---

## Best Practices

✅ **Do**:
- Use clear, consistent naming (`IA_AbilityName`)
- Group related inputs in the same IMC
- Test input in multiplayer early
- Use different keys for different abilities
- Provide feedback when input is ignored (e.g., on cooldown)

❌ **Don't**:
- Reuse the same key for multiple abilities
- Forget to add the IMC to the PlayerController
- Rely on default key bindings (be explicit)
- Ignore client-server input replication
- Bind input in both AbilitySet and manually (double binding)

---

## Next Steps

- 📊 [Creating Attribute Sets](10-Creating-Attribute-Sets)
- 💥 [Creating Damage and Healing Effects](11-Creating-Damage-Healing-Effects)
- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
