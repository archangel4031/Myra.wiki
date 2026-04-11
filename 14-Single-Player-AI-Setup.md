# 14 - Single-Player AI Setup

This page covers how to use GAS with AI-controlled characters in single-player games.

---

## AI vs Player-Controlled GAS

### Key Differences

| Aspect | Player Character | AI Character |
|--------|------------------|--------------|
| **ASC Location** | PlayerState (multiplayer-ready) | Character (simpler) |
| **Replication** | Mixed mode | Full mode (single-player) |
| **Input** | Player input system | Behavior Tree / AI logic |
| **Ability Activation** | Input-triggered | Code-triggered |
| **Decision Making** | Player | Behavior Tree / AI Controller |

---

## Step 1: Set Up ASC on AI Character

### Why Character Instead of PlayerState?

For **single-player AI**, you don't need the PlayerState architecture:

- No multiplayer replication concerns
- Simpler setup
- AI characters don't have PlayerStates
- Character persists for the character's lifetime

### Add ASC to Character

1. Open your **AI Character** Blueprint
2. In **Components**, add `MyraAbilitySystemComponent`
3. Name it (e.g., `AbilitySystem`)

---

## Step 2: Configure Replication Mode

For single-player, use **Full** replication mode:

```
Event BeginPlay (AI Character)
  └── Get MyraAbilitySystemComponent
  └── Set Replication Mode: Full
  └── Initialize ASC
```

> **Note**: If you plan to add multiplayer later, use **Mixed** mode from the start.

---

## Step 3: Grant Ability Sets

### Same as Player Characters

```
Event BeginPlay (Server/Single-Player)
  └── Initialize ASC
  └── Grant Ability Set: DA_AbilitySet_EnemyMelee
  └── Grant Ability Set: DA_AbilitySet_EnemyDefensive
```

### Grant Attribute Sets

```
Grant Ability Set
  └── (Includes attribute sets from the AbilitySet)
  └── (Or spawn manually if not using AbilitySets)
```

---

## Step 4: Create AI Abilities

### Same Process as Player Abilities

Create abilities inheriting from `MyraGameplayAbility`:

```
GA_EnemyFireball
GA_EnemyMeleeAttack
GA_EnemyShield
```

### Differences

| Aspect | Player Ability | AI Ability |
|--------|----------------|------------|
| **Activation** | OnInputTriggered | Manual |
| **Input Binding** | Required | Not needed |
| **Trigger** | Player input | Behavior Tree task / Code |

### Manual Activation Setup

In the ability Blueprint:

```
Class Defaults
  └── Activation Policy: Manual
```

---

## Step 5: Trigger AI Abilities from Behavior Trees

### Create a Behavior Tree Task

1. Create a **Behavior Tree** for your AI
2. Add a **Task** node (e.g., `BTTask_UseFireballAbility`)
3. Create a Blueprint Task class or use existing nodes

### Example: Simple Ability Task

**BTTask_UseAbility**:

```
Execute Task
  └── Get AI Character (from Blackboard)
  └── Get ASC
  └── Try Activate Ability
        └── By Class: GA_EnemyFireball
        └── Or By Tag: Myra.Ability.EnemyFireball
  └── Finish Execute (Success)
```

### Behavior Tree Example

```
AI Behavior Tree
  └── Selector
        ├── Can Use Fireball?
        │     └── Is Off Cooldown?
        │     └── Has Target in Range?
        │     └── Sequence
        │           └── BTTask_UseFireballAbility
        └── Melee Attack
              └── Is Target Close?
              └── Sequence
                    └── BTTask_UseMeleeAttack
```

---

## Step 6: Set Up AI Attribute Sets

### Same as Player Characters

Use the same or different attribute sets for enemies:

```
AI Character
  └── MyraAttributeSet (Health, Mana, etc.)
  └── BP_EnemyAttributes (AttackPower, Defense, etc.)
```

### Initialize AI Stats

```
Event BeginPlay
  └── Apply GE_InitializeEnemyStats
        ├── Health: 100
        ├── MaxHealth: 100
        ├── AttackPower: 30
        └── Defense: 20
```

---

## Step 7: AI Damage Handling

### Same Pipeline as Player

AI characters use the same damage pipeline:

```
Player attacks AI
  └── Apply GE_FireballDamage to AI ASC
  └── Damage meta-attribute modified
  └── Execution converts to Health reduction
  └── AI Health decreases
```

### AI Death Detection

```
Listen for Health attribute change
  └── Branch: Health <= 0?
        ├─ Yes → Trigger AI Death
        │     └── Apply Myra.Status.Dead tag
        │     └── Cancel active abilities
        │     └── Play death animation
        │     └── Drop loot (optional)
        │     └── Destroy character (optional)
        └─ No → Continue fighting
```

---

## AI Ability Decision Making

### Simple Cooldown Check

```
(Before using ability)
  └── Get ASC
  └── Get Cooldown Time Remaining: Myra.Cooldown.EnemyFireball
  └── Branch: Cooldown == 0?
        ├─ Yes → Activate ability
        └─ No → Use different ability or wait
```

### Health-Based Decisions

```
(Check if AI should heal)
  └── Get Health attribute
  └── Branch: Health < 30%?
        ├─ Yes → Use healing ability
        └─ No → Use attack abilities
```

---

## Example: Simple Enemy with Fireball

### Setup

```
Enemy Character Blueprint
  ├── MyraAbilitySystemComponent
  ├── Granted AbilitySets:
  │   └── DA_AbilitySet_EnemyFireball
  └── AI Controller
        └── Behavior Tree: BT_EnemyAI
              └── BTTask_FireballAttack
```

### Fireball Ability

```
GA_EnemyFireball
  └── Activation Policy: Manual
  └── Cost: 10 Mana
  └── Cooldown: 3 seconds
  └── Logic:
        └── Get target from Blackboard
        └── Spawn fireball projectile toward target
        └── Apply damage to target
        └── End Ability
```

### Behavior Tree Task

```
BTTask_FireballAttack
  └── Execute
        └── Get Enemy Character
        └── Get ASC
        └── Try Activate Ability: GA_EnemyFireball
        └── Wait for ability to end
        └── Finish Task
```

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| AI abilities not activating | Wrong activation policy | Set to Manual, not OnInputTriggered |
| AI stats show 0 | Attribute set not spawned | Grant AbilitySet or spawn manually |
| Abilities work on client only | Single-player confusion | Use Full replication or server-only |
| AI uses abilities too often | No cooldown check | Add cooldown check in Behavior Tree |
| AI death not triggering | Not listening to Health | Bind to attribute change event |

---

## Best Practices

✅ **Do**:
- Use Character-based ASC for single-player AI
- Use Full replication mode (or Mixed for future multiplayer)
- Set activation policy to Manual for AI abilities
- Use Behavior Trees for ability decision-making
- Check cooldowns before activating abilities
- Handle AI death properly (cancel abilities, play animation)

❌ **Don't**:
- Put AI ASC on PlayerState (unnecessary for single-player)
- Use input-based activation for AI abilities
- Let AI spam abilities without cooldown checks
- Forget to initialize AI attributes
- Ignore ability cancellation on death
- Hardcode ability usage; use data-driven decisions

---

## Next Steps

- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
- 💀 [Triggering Death Properly](16-Triggering-Death-Properly)
- 🎭 [Character Data Pawn Extension](13-Character-Data-Pawn-Extension)
