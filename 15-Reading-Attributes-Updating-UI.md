# 15 - Reading Attributes and Updating UI

This page covers how to read attribute values and update UI elements (health bars, mana bars, etc.) efficiently.

---

## Why Not Poll Every Frame?

### The Problem

```
❌ BAD: Event Tick
        └── Get Health attribute
        └── Update health bar
```

**Issues**:
- Runs 60+ times per second
- Wastes CPU cycles
- Can cause UI stuttering
- Unnecessary when attributes change infrequently

### The Solution

Use **attribute change delegates** (callbacks):

```
✅ GOOD: Event BeginPlay
        └── Bind to Health attribute change
        └── Callback: Update health bar only when Health changes
```

---

## Step 1: Get Attribute Values

### Using GetNumericAttribute

```
Get Numeric Attribute
  └── Attribute Name: "Health"
  └── Returns: Current Health value (float)
```

### From Character Blueprint

```
(Get cached ASC)
  └── Get Numeric Attribute: Health
  └── Store or display value
```

### From PlayerState (for HUD)

```
(Get PlayerState)
  └── Cast to BP_MyraPlayerState
  └── Get ASC
  └── Get Numeric Attribute: Health
```

---

## Step 2: Listen for Attribute Changes

### Attribute Change Event

Myra provides callbacks when attributes change:

```
Event BeginPlay (Character or UI Widget)
  └── Get ASC
  └── Bind to Attribute Change Event
        └── Attribute: Health
        └── Callback: OnHealthChanged(float NewValue)
```

### OnHealthChanged Callback

```
OnHealthChanged (NewValue)
  └── (NewValue = new Health value)
  └── Update health bar
  └── Update health text
  └── Trigger effects (damage flash, low-health warning)
```

---

## Step 3: Set Up UI Widget

### Create the Widget

1. Right-click → **User Interface > Widget Blueprint**
2. Name it (e.g., `WBP_PlayerHUD`, `WBP_HealthBar`)
3. Open the Widget Blueprint

### Widget Structure

```
WBP_PlayerHUD
  ├── HealthBar (Progress Bar)
  │     └── Percent: Bound to Health / MaxHealth
  ├── HealthText (Text Block)
  │     └── Text: "Health: 100 / 100"
  ├── ManaBar (Progress Bar)
  │     └── Percent: Bound to Mana / MaxMana
  └── ManaText (Text Block)
        └── Text: "Mana: 50 / 50"
```

---

## Step 4: Bind Attributes in Widget

### In Widget Blueprint

**Event Construct**:

```
Event Construct
  └── Get Player State (or Character)
  └── Get ASC
  └── Bind to Health Change
        └── Callback: OnHealthChanged
  └── Bind to Mana Change
        └── Callback: OnManaChanged
  └── Bind to Stamina Change
        └── Callback: OnStaminaChanged
```

### OnHealthChanged Implementation

```
OnHealthChanged (NewHealth)
  └── Get MaxHealth attribute
  └── Calculate Percent: NewHealth / MaxHealth
  └── Set HealthBar Percent
  └── Format Text: "Health: " + Round(NewHealth) + " / " + Round(MaxHealth)
  └── Set HealthText
```

---

## Step 5: Update UI from PlayerState

### HUD Accessing PlayerState ASC

```
(HUD Widget)
  └── Get Player Controller
  └── Get Player State
  └── Cast to BP_MyraPlayerState
  └── Get ASC
  └── Bind to attribute changes
```

### Caching the Reference

```
Event Construct
  └── Cache ASC reference
  └── Bind to all needed attributes
        ├── Health
        ├── MaxHealth
        ├── Mana
        ├── MaxMana
        └── Stamina
```

---

## Formatting Values

### Rounding Numbers

Attributes are floats, but UI often displays integers:

```
Format Value
  └── Round(NewHealth) → Integer
  └── Convert to Text
```

### Percentages

For progress bars:

```
Calculate Percent
  └── Current / Max → Percent (0.0 to 1.0)
  └── Set Progress Bar Percent
```

### Text Formatting

```
Format Health Text
  └── "Health: " + Round(Health) + " / " + Round(MaxHealth)
  └── Example output: "Health: 85 / 100"
```

---

## Client-Side Prediction and UI

### The Issue

In multiplayer, there can be a **delay** between server attribute changes and client updates.

### Solutions

| Approach | Description | Trade-off |
|----------|-------------|-----------|
| **Wait for server** | UI updates only when server confirms | Accurate but delayed |
| **Client prediction** | UI predicts changes immediately | Responsive but can desync |
| **Hybrid** | Predict locally, correct when server updates | Best balance |

### Recommended: Hybrid Approach

```
(Local ability activation)
  └── Predict mana cost
  └── Update UI immediately (predicted value)
  └── Server processes ability
  └── Server replicates actual mana value
  └── UI corrects to actual value
```

---

## Common UI Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| UI not updating | Not bound to attribute changes | Use attribute change callbacks |
| Values showing 0 | ASC not initialized | Wait for initialization before reading |
| Delayed updates | Waiting for server replication | Use client-side prediction |
| UI flickering | Polling every frame | Switch to event-driven updates |
| Wrong player's stats | Wrong ASC reference | Verify PlayerState cast |
| Percent bar doesn't fill | Not dividing by Max | Calculate Current / Max |

---

## Advanced: Attribute Multipliers

### Displaying Modified Values

Sometimes you want to display a **modified** value (e.g., with buffs):

```
Get Effective AttackPower
  └── Get Base AttackPower
  └── Get buff multipliers
  └── Calculate: Base × (1 + BuffBonus)
  └── Display modified value
```

---

## Advanced: Attribute Thresholds

### Trigger Events at Thresholds

```
OnHealthChanged (NewHealth)
  └── Branch: Newhealth < 25% of MaxHealth?
        ├─ Yes → Play low-health warning sound
        └─ No → Stop warning sound
  └── Branch: NewHealth == 0?
        └─ Yes → Trigger death sequence (see page 16)
```

---

## Example: Complete Health Bar Widget

### Widget Blueprint: WBP_HealthBar

```
Components:
  ├── HealthBar (Progress Bar)
  ├── HealthText (Text Block)
  └── LowHealthWarning (Image, hidden by default)

Event Graph:
  Event Construct
    └── Get ASC (from PlayerState or Character)
    └── Bind to Health Change → OnHealthChanged
    └── Bind to MaxHealth Change → OnMaxHealthChanged
  
  OnHealthChanged (NewValue)
    └── Get MaxHealth
    └── Set HealthBar Percent = NewValue / MaxHealth
    └── Set HealthText = Round(NewValue) + " / " + Round(MaxHealth)
    └── Branch: NewValue < 25% of MaxHealth?
          ├─ Yes → Show LowHealthWarning
          └─ No → Hide LowHealthWarning
  
  OnMaxHealthChanged (NewValue)
    └── Update health bar to reflect new max
```

---

## Best Practices

✅ **Do**:
- Use attribute change callbacks instead of polling
- Cache the ASC reference in UI widgets
- Round values for display (avoid decimals in UI)
- Calculate percentages correctly (Current / Max)
- Handle client-server delays with prediction
- Provide visual feedback for changes (damage flash, healing glow)

❌ **Don't**:
- Poll attributes in Event Tick
- Forget to unbind callbacks on widget destruction
- Display raw float values (round them)
- Ignore multiplayer replication delays
- Hardcode max values (read MaxHealth dynamically)
- Update UI from the server (update on client)

---

## Next Steps

- 💀 [Triggering Death Properly](16-Triggering-Death-Properly)
- ⚔️ [Creating Damage and Healing Effects](11-Creating-Damage-Healing-Effects)
- 🛠️ [Troubleshooting](17-Troubleshooting)
