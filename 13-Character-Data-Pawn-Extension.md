# 13 - Optional Workflow: Character Data Pawn Extension Component

This page covers the optional `MyraCharacterData` and `MyraPawnExtensionComponent` workflow for data-driven character configuration.

---

## Overview

Myra provides an **optional** workflow for defining characters through Data Assets instead of hardcoding setup in Blueprints.

### Components

| Component | Purpose |
|-----------|---------|
| `UMyraCharacterData` | Data Asset defining a character's configuration |
| `UMyraPawnExtensionComponent` | Component that applies CharacterData to a Pawn/Character |

> **Note**: This workflow is **optional**. You can set up characters manually if you prefer.

---

## When to Use This Workflow

### Use CharacterData If:

- ✅ You have **multiple playable characters**
- ✅ You want **data-driven design** (easy to swap/load characters)
- ✅ You want **centralized configuration** (one asset per character)
- ✅ You're building a **class/loadout system**

### Skip This Workflow If:

- ❌ You have only **one player character**
- ❌ You prefer **direct Blueprint setup**
- ❌ You're **prototyping quickly**
- ❌ You don't need character swapping

---

## Step 1: Create a MyraCharacterData Asset

1. In the Content Browser, right-click → **Miscellaneous > Data Asset**
2. Select class: `MyraCharacterData`
3. Name it (e.g., `DA_CharacterData_Warrior`, `DA_CharacterData_Mage`)
4. Double-click to open the Data Asset editor

---

## Step 2: Configure Character Data

### Available Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Mesh** | SkeletalMesh | Character's visual mesh | `SK_Warrior` |
| **Animation Blueprint** | AnimBlueprint | Character's animation logic | `ABP_Warrior` |
| **Starting Ability Sets** | Array<MyraAbilitySet> | AbilitySets to grant on spawn | `DA_AbilitySet_WarriorCombat` |
| **Starting Attribute Effects** | Array<GameplayEffect> | Effects to initialize attributes | `GE_InitializeWarriorStats` |
| **Movement Speed** | Float | Base movement speed | `600.0` |

### Example: Warrior Character Data

```
DA_CharacterData_Warrior
  ├── Mesh: SK_Warrior
  ├── Animation BP: ABP_Warrior
  ├── Starting Ability Sets:
  │   ├── DA_AbilitySet_WarriorMelee
  │   └── DA_AbilitySet_WarriorDefensive
  ├── Starting Attribute Effects:
  │   └── GE_InitializeWarriorStats
  │         ├── Health: 150
  │         ├── MaxHealth: 150
  │         ├── AttackPower: 60
  │         └── Defense: 40
  └── Movement Speed: 600.0
```

### Example: Mage Character Data

```
DA_CharacterData_Mage
  ├── Mesh: SK_Mage
  ├── Animation BP: ABP_Mage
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
  └── Movement Speed: 550.0
```

---

## Step 3: Add Pawn Extension Component

### To Your Character Blueprint

1. Open your **Character** Blueprint
2. In the **Components** panel, click **Add Component**
3. Search for and add `MyraPawnExtensionComponent`
4. Name it (e.g., `PawnExtension`)

---

## Step 4: Apply CharacterData at Runtime

### On Character Spawn

```
Event BeginPlay (Character)
  └── Get MyraPawnExtensionComponent
  └── Apply Character Data
        └── Character Data: DA_CharacterData_Warrior
```

### Dynamic Character Swapping

```
(Class Change Triggered)
  └── Get MyraPawnExtensionComponent
  └── Remove Current Character Data
  └── Apply New Character Data
        └── Character Data: DA_CharacterData_Mage
  └── Update mesh, abilities, stats automatically
```

---

## What Happens When You Apply CharacterData?

The `MyraPawnExtensionComponent` handles:

1. **Mesh Swap**: Sets the Character's mesh to the one in CharacterData
2. **Animation BP**: Assigns the animation blueprint
3. **Ability Sets**: Grants all starting ability sets
4. **Attribute Effects**: Applies initialization effects
5. **Movement Speed**: Updates the Character's movement settings

### Internal Flow

```
Apply CharacterData
  └── Set SkeletalMesh
  └── Set AnimBP
  └── For each AbilitySet:
        └── Grant Ability Set
  └── For each Attribute Effect:
        └── Apply Gameplay Effect
  └── Set Movement Speed
```

---

## Benefits of This Workflow

### Centralized Configuration

All character data in **one asset**:

```
DA_CharacterData_Warrior
  ├── Visual: Mesh, AnimBP
  ├── Gameplay: AbilitySets, Attribute Effects
  └── Movement: Speed
```

### Easy Character Swapping

Change characters by swapping one Data Asset:

```
Remove DA_CharacterData_Warrior
Apply DA_CharacterData_Mage
→ Everything updates automatically
```

### Data-Driven Design

Add new characters by creating new Data Assets:

```
DA_CharacterData_Archer
DA_CharacterData_Rogue
DA_CharacterData_Paladin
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
  └── Set Mesh manually
  └── Set AnimBP manually
  └── Grant AbilitySets manually
  └── Apply stat effects manually
  └── Set movement speed manually
```

This is more work upfront but gives you full control.

---

## Example: Multiple Playable Characters

### Setup

Create CharacterData for each character:

```
DA_CharacterData_Warrior
DA_CharacterData_Mage
DA_CharacterData_Archer
```

### Character Selection Screen

```
(Player selects character)
  └── Store selected CharacterData
  └── Start level with that data
```

### In-Game Application

```
Character BeginPlay
  └── Get MyraPawnExtensionComponent
  └── Apply SelectedCharacterData
```

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Mesh doesn't change | Wrong mesh reference | Verify SkeletalMesh is valid |
| Abilities not granted | CharacterData not applied | Ensure `Apply` function is called |
| Attributes show 0 | Initialization effect missing | Add stat init effect to CharacterData |
| AnimBP doesn't work | Wrong AnimBP class | Check AnimBP matches skeleton |
| Movement speed unchanged | Speed field ignored | Verify field is wired to movement component |

---

## Best Practices

✅ **Do**:
- Use CharacterData for multiple characters
- Keep CharacterData organized and named clearly
- Test character swapping thoroughly
- Validate all references (mesh, AnimBP, AbilitySets)
- Use this workflow for data-driven design

❌ **Don't**:
- Overcomplicate simple projects with this workflow
- Forget to include initialization effects
- Hardcode character-specific logic in Character BP
- Skip validation of Data Asset references
- Mix manual setup with CharacterData (pick one approach)

---

## Next Steps

- 🤖 [Single-Player AI Setup](14-Single-Player-AI-Setup)
- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
