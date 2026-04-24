# 13 - Optional Workflow: Pawn Data Extension Component

This page covers the optional `MyraPawnData` and `MyraPawnExtensionComponent` workflow for data-driven pawn configuration.

---

## Overview

Myra provides an **optional** workflow for defining pawns through Data Assets instead of hardcoding setup in Blueprints.

### Components

| Component | Purpose |
|-----------|---------|
| `UMyraPawnData` | Data Asset defining a pawn's configuration |
| `UMyraPawnExtensionComponent` | Component that applies PawnData to a Pawn/Character |

> **Note**: This workflow is **optional**. You can set up pawns manually if you prefer.

---

## When to Use This Workflow

### Use PawnData If:

- ✅ You have **multiple playable pawns**
- ✅ You want **data-driven design** (easy to swap/load pawns)
- ✅ You want **centralized configuration** (one asset per pawn)
- ✅ You're building a **class/loadout system**

### Skip This Workflow If:

- ❌ You have only **one player character**
- ❌ You prefer **direct Blueprint setup**
- ❌ You're **prototyping quickly**
- ❌ You don't need character swapping

---

## Step 1: Create a MyraPawnData Asset

1. In the Content Browser, right-click → **Miscellaneous > Data Asset**
2. Select class: `MyraPawnData`
3. Name it (e.g., `DA_PawnData_Warrior`, `DA_PawnData_Mage`)
4. Double-click to open the Data Asset editor

---

## Step 2: Configure Pawn Data

### Available Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Starting Ability Sets** | Array<MyraAbilitySet> | AbilitySets to grant on spawn | `DA_AbilitySet_WarriorCombat` |
| **Starting Attribute Effects** | Array<GameplayEffect> | Effects to initialize attributes | `GE_InitializeWarriorStats` |


### Example: Warrior Pawn Data

```
DA_PawnData_Warrior
  ├── Starting Ability Sets:
  │   ├── DA_AbilitySet_WarriorMelee
  │   └── DA_AbilitySet_WarriorDefensive
  ├── Starting Attribute Effects:
  │   └── GE_InitializeWarriorStats
  │         ├── Health: 150
  │         ├── MaxHealth: 150
  │         ├── AttackPower: 60
  │         └── Defense: 40
```

### Example: Mage Pawn Data

```
DA_PawnData_Mage
  ├── Starting Ability Sets:
  │   ├── DA_AbilitySet_MageSpells
  │   └── DA_AbilitySet_MageUtility
  ├── Starting Attribute Effects:
  │   └── GE_InitializeMageStats
  │         ├── Health: 100
  │         ├── MaxHealth: 100
  │         ├── Mana: 200
  │         ├── MaxMana: 200
  │         └── MagicPower: 80
```

---

## Step 3: Add Pawn Extension Component

### To Your Character Blueprint

1. Open your **Character** Blueprint
2. In the **Components** panel, click **Add Component**
3. Search for and add `MyraPawnExtensionComponent`
4. Name it (e.g., `PawnExtension`)

> **Note**: It is present by default on MyraCharacter.

---

## Step 4: Apply PawnData at Runtime

### On Character Spawn

```
Event BeginPlay (Character)
  └── Get MyraPawnExtensionComponent
  └── Apply Pawn Data
        └── Pawn Data: DA_PawnData_Warrior
```

### Dynamic Character Swapping

```
(Class Change Triggered)
  └── Get MyraPawnExtensionComponent
  └── Remove Current Pawn Data
  └── Apply New Pawn Data
        └── Pawn Data: DA_PawnData_Mage
  └── Update abilities, stats automatically
```

---

## What Happens When You Apply PawnData?

The `MyraPawnExtensionComponent` handles:

3. **Ability Sets**: Grants all starting ability sets
4. **Attribute Effects**: Applies initialization effects
5. **Movement Speed**: Updates the Character's movement settings

### Internal Flow

```
Apply PawnData
  └── For each AbilitySet:
        └── Grant Ability Set
  └── For each Attribute Effect:
        └── Apply Gameplay Effect
```

---

## Benefits of This Workflow

### Centralized Configuration

All pawn data in **one asset**:

```
DA_PawnData_Warrior
  ├── Gameplay: AbilitySets, Attribute Effects
```

### Easy Character Swapping

Change characters by swapping one Data Asset:

```
Remove DA_PawnData_Warrior
Apply DA_PawnData_Mage
→ Everything updates automatically
```

### Data-Driven Design

Add new characters by creating new Data Assets:

```
DA_PawnData_Archer
DA_PawnData_Rogue
DA_PawnData_Paladin
```

No Blueprint code changes required.

---

## When NOT to Use This Workflow

### Direct Setup Is Fine For:

- Single-player games with one character
- Quick prototypes
- Simple projects that don't need character swapping
- Teams that prefer explicit Blueprint setup

### Alternative: Manual Setup

```
Character BeginPlay
  └── Grant AbilitySets manually
  └── Apply stat effects manually
```

This is more work upfront but gives you full control.

---

## Example: Multiple Playable Characters

### Setup

Create PawnData for each character:

```
DA_PawnData_Warrior
DA_PawnData_Mage
DA_PawnData_Archer
```

### Character Selection Screen

```
(Player selects character)
  └── Store selected PawnData
  └── Start level with that data
```

### In-Game Application

```
Character BeginPlay
  └── Get MyraPawnExtensionComponent
  └── Apply SelectedPawnData
```

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Abilities not granted | PawnData not applied | Ensure `Apply` function is called |
| Attributes show 0 | Initialization effect missing | Add stat init effect to PawnData |

---

## Best Practices

✅ **Do**:
- Use PawnData for multiple characters
- Keep PawnData organized and named clearly
- Test character swapping thoroughly
- Validate all references (mesh, AnimBP, AbilitySets)
- Use this workflow for data-driven design

❌ **Don't**:
- Overcomplicate simple projects with this workflow
- Forget to include initialization effects
- Hardcode pawn-specific logic in Pawn BP
- Skip validation of Data Asset references
- Mix manual setup with PawnData (pick one approach)

---

## Next Steps

- 🤖 [Single-Player AI Setup](14-Single-Player-AI-Setup)
- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
