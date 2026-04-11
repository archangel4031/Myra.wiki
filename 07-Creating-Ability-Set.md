# 07 - Creating an Ability Set

This page covers how to create and configure **MyraAbilitySet** Data Assets to group abilities, effects, and attribute sets together.

---

## What Is a MyraAbilitySet?

A `MyraAbilitySet` is a **Data Asset** that packages:

- **Abilities** to grant (with input bindings)
- **Attribute Sets** to spawn
- **Gameplay Effects** to apply immediately

**Analogy**: Think of an AbilitySet as a **loadout** or **kit**. Instead of granting abilities one-by-one, you grant a complete package.

---

## Why Use Ability Sets?

| Benefit | Explanation |
|---------|-------------|
| **Organization** | Group related abilities together (combat, movement, utility) |
| **Simplicity** | Grant multiple things with one function call |
| **Flexibility** | Swap loadouts easily (e.g., warrior vs mage kits) |
| **Maintainability** | Change what a loadout grants without touching character code |

---

## Step 1: Create an Ability Set Data Asset

1. In the Content Browser, right-click → **Miscellaneous > Data Asset**
2. In the class picker, search for and select `MyraAbilitySet`
3. Name it using the `DA_` or `AS_` prefix (e.g., `DA_AbilitySet_PlayerCombat`, `AS_MageKit`)
4. Double-click to open the Data Asset editor

---

## Step 2: Configure Granted Abilities

The **Granted Abilities** array is the core of the AbilitySet.

### Adding an Ability

1. In the **Granted Abilities** array, click the `+` button
2. Fill in the following fields:

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| **Ability Class** | TSubclassOf | The ability Blueprint to grant | `GA_Fireball_C` |
| **Input Action** | UInputAction | Input action that triggers the ability | `IA_Fireball` |
| **Ability Level** | int32 | Starting level for the ability | `1` |
| **Activation Policy** | Enum | How the ability activates (usually set on the ability itself) | `OnInputTriggered` |
| **Activation Tags** | GameplayTag | Optional tag for identifying the ability | `Myra.Ability.Fireball` |

### Example: Combat Abilities

```
Granted Abilities [
  {
    Ability Class: GA_Fireball
    Input Action: IA_Fireball
    Ability Level: 1
    Activation Tags: Myra.Ability.Fireball
  },
  {
    Ability Class: GA_MeleeAttack
    Input Action: IA_MeleeAttack
    Ability Level: 1
    Activation Tags: Myra.Ability.MeleeAttack
  },
  {
    Ability Class: GA_Block
    Input Action: IA_Block
    Ability Level: 1
    Activation Tags: Myra.Ability.Block
  }
]
```

---

## Step 3: Configure Extra Attribute Sets

If your character needs additional attribute sets beyond the default `MyraAttributeSet`, add them here.

### Adding Attribute Sets

1. In the **Attribute Sets** array, click the `+` button
2. Add the attribute set class to spawn

**Example**:
```
Attribute Sets [
  BP_CombatAttributes,
  BP_MovementAttributes
]
```

> **Note**: These attribute sets will be **spawned automatically** when the AbilitySet is granted.

---

## Step 4: Configure Gameplay Effects

Add gameplay effects that should be applied **immediately** when the AbilitySet is granted.

### Use Cases

- **Starting stat values** (initialize attributes to character-specific values)
- **Passive buffs** (always-on bonuses from the loadout)
- **Initial status effects** (spawn protection, etc.)

### Adding Effects

1. In the **Gameplay Effects** array, click the `+` button
2. Add the gameplay effect class

**Example**:
```
Gameplay Effects [
  GE_InitializePlayerStats,
  GE_PassiveHealthRegen
]
```

---

## Complete Example: Player Combat Loadout

```
DA_AbilitySet_PlayerCombat
├── Granted Abilities
│   ├── GA_Fireball (Input: IA_Fireball, Level: 1)
│   ├── GA_MeleeAttack (Input: IA_MeleeAttack, Level: 1)
│   └── GA_Block (Input: IA_Block, Level: 1)
│
├── Attribute Sets
│   └── BP_CombatAttributes
│
└── Gameplay Effects
    ├── GE_InitializeCombatStats
    └── GE_PassiveHealthRegen
```

---

## Naming Conventions

Use consistent naming for clarity:

| Pattern | Example | Purpose |
|---------|---------|---------|
| `DA_AbilitySet_*` | `DA_AbilitySet_PlayerCombat` | Data Asset naming |
| `AS_*` | `AS_MageKit` | Shorter alternative |
| `*Kit` | `WarriorKit`, `MageKit` | Class/loadout-style naming |

---

## Multiple Ability Sets

You can grant **multiple AbilitySets** to a single character:

```
Grant Ability Sets:
  ├── DA_AbilitySet_PlayerCombat (attacks, blocks)
  ├── DA_AbilitySet_PlayerMovement (dash, double jump)
  └── DA_AbilitySet_PlayerPassives (regeneration, buffs)
```

This allows modular loadout construction.

---

## Swapping Ability Sets

You can **remove** an AbilitySet and **grant** a new one (e.g., class change):

```
(Character class change)
  └── Remove Ability Set: DA_AbilitySet_WarriorKit
  └── Grant Ability Set: DA_AbilitySet_MageKit
```

> **Warning**: Removing an AbilitySet may remove granted abilities and attribute sets. Test thoroughly.

---

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Forgetting Input Action | Ability granted but not triggerable | Always set Input Action in the AbilitySet |
| Not setting Ability Level | Abilities may default to 0 | Set explicit level (usually `1`) |
| Empty Attribute Sets | Attributes not spawned | Add attribute sets if abilities depend on custom attributes |
| Wrong effect timing | Effects apply at wrong time | Use Gameplay Effects array for "on grant" effects |

---

## Best Practices

✅ **Do**:
- Group abilities logically (combat, movement, passives)
- Use clear, descriptive names
- Set Input Actions for all input-driven abilities
- Include initialization effects if needed
- Test the AbilitySet in isolation before integrating

❌ **Don't**:
- Put unrelated abilities in the same set
- Forget to configure input actions
- Overload a single AbilitySet with too many abilities
- Hardcode ability counts; use multiple sets for modularity

---

## Next Steps

- 🎁 [Granting the Ability Set](08-Granting-Ability-Set)
- ⚔️ [Creating Abilities](06-Creating-Abilities)
- 🎯 [Binding Input to Abilities](09-Binding-Input-to-Abilities)
