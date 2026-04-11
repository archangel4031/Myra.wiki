# 11 - Creating Damage and Healing Effects

This page covers how to create gameplay effects for damage, healing, and other attribute modifications.

---

## Understanding the Damage/Healing Pipeline

### How Damage Works in GAS

Myra uses a **meta-attribute** pipeline for damage:

```
1. GameplayEffect modifies "Damage" attribute
2. Execution calculation intercepts the damage
3. Execution converts Damage → Health reduction
4. Health attribute is decreased
```

### Why Use Meta Attributes?

| Benefit | Explanation |
|---------|-------------|
| **Flexibility** | Same damage effect can work differently on different characters |
| **Modularity** | Damage calculation is separate from damage application |
| **Shielding** | Easy to add shields that absorb damage before health |
| **Extensibility** | Add armor, resistances, damage multipliers easily |

---

## The Default Pipeline

### Base Attributes Involved

| Attribute | Purpose | Notes |
|-----------|---------|-------|
| `Damage` | Meta-attribute for incoming damage | Not displayed in UI |
| `Healing` | Meta-attribute for incoming healing | Not displayed in UI |
| `Health` | Actual health value | Displayed in UI, clamped by MaxHealth |
| `MaxHealth` | Maximum health | Derived attribute |

### Default Execution

Myra includes a default execution that:

1. Receives damage applied to the `Damage` attribute
2. Converts it 1:1 to Health reduction
3. Applies the health change

---

## Step 1: Create a Damage GameplayEffect

1. In the Content Browser, right-click → **Gameplay Effect**
2. Name it using the `GE_` prefix (e.g., `GE_FireballDamage`, `GE_MeleeDamage`)
3. Double-click to open the GameplayEffect editor

### Configure Duration

| Duration Policy | Use Case |
|-----------------|----------|
| **Instant** | Immediate damage (fireball, melee hit) |
| **Duration** | Damage over time (poison, burn) |
| **Infinite** | Constant modifier (damage aura) |

**For most damage**: Use **Instant**

### Add Damage Modifier

1. In the **Modifiers** section, click `+`
2. Configure the modifier:

| Field | Value | Description |
|-------|-------|-------------|
| **Attribute** | `Damage` | The meta-attribute to modify |
| **Modifier Magnitude** | `Static` or `AttributeBased` | Damage amount |
| **Modifier Operator** | `Add` | Add to the current value |

### Static Damage Example

```
GE_FireballDamage
  └── Duration: Instant
  └── Modifiers:
        └── Damage:
              ├── Modifier Magnitude: Static
              ├── Magnitude Value: 25.0
              └── Modifier Operator: Add
```

### Attribute-Based Damage Example

Damage based on the attacker's `AttackPower`:

```
GE_MeleeDamage
  └── Duration: Instant
  └── Modifiers:
        └── Damage:
              ├── Modifier Magnitude: AttributeBased
              ├── Attribute: AttackPower (from Source/Attacker)
              ├── Coefficient: 1.0 (100% of AttackPower)
              └── Modifier Operator: Add
```

---

## Step 2: Create a Healing GameplayEffect

Healing works the same way, but modifies the `Healing` meta-attribute (or directly modifies `Health`).

### Option 1: Via Healing Meta-Attribute

```
GE_Heal
  └── Duration: Instant
  └── Modifiers:
        └── Healing:
              ├── Modifier Magnitude: Static
              ├── Magnitude Value: 30.0
              └── Modifier Operator: Add
```

The default execution converts `Healing` → Health increase.

### Option 2: Direct Health Modification

```
GE_DirectHeal
  └── Duration: Instant
  └── Modifiers:
        └── Health:
              ├── Modifier Magnitude: Static
              ├── Magnitude Value: 30.0
              └── Modifier Operator: Add
```

> **Note**: Direct modification bypasses the execution pipeline. Use this for simple healing, but use the meta-attribute pipeline if you want healing modifiers (e.g., reduced healing debuff).

---

## Step 3: Apply Effects from Abilities

### In Ability Blueprint

```
ActivateAbility
  └── Get Target Actor (enemy)
  └── Get Target ASC
  └── Make Gameplay Effect Spec Handle
        └── Effect Class: GE_FireballDamage
  └── Apply Gameplay Effect Spec to Target
        └── Target: Enemy ASC
  └── End Ability
```

### Making a Spec Handle

```
Make Spec Handle
  └── Effect Class: GE_FireballDamage
  └── (Optional) Set magnitude overrides
  └── (Optional) Set context (who caused this)
```

---

## Advanced: Damage Over Time (DoT)

### Create a Duration-Based Effect

```
GE_PoisonDoT
  └── Duration: Duration
  └── Duration Magnitude: 5.0 (seconds)
  └── Period: 1.0 (apply every second)
  └── Modifiers:
        └── Damage:
              ├── Modifier Magnitude: Static
              ├── Magnitude Value: 5.0 (per tick)
              └── Modifier Operator: Add
```

### Behavior

- Applies 5 damage every 1 second
- Lasts for 5 seconds
- Total damage: 25 (if not cleansed)

---

## Advanced: Critical Hits

### Add Crit Chance Logic

In your ability Blueprint:

```
ActivateAbility
  └── Get Attacker ASC
  └── Get Numeric Attribute: CritChance
  └── Random Float (0-100)
  └── Branch: Random < CritChance?
        ├─ Yes (Critical Hit):
        │     └── Make Spec Handle: GE_CriticalDamage
        │           └── Set magnitude: BaseDamage × CritDamageMultiplier
        └─ No (Normal Hit):
              └── Make Spec Handle: GE_NormalDamage
                    └── Set magnitude: BaseDamage
  └── Apply Spec to Target
```

---

## Advanced: Lifesteal

### Damage Heals the Attacker

```
(Apply Damage)
  └── Apply GE_FireballDamage to Enemy
  └── Get Damage Amount
  └── Calculate Lifesteal (e.g., 20% of damage)
  └── Make Spec Handle: GE_LifestealHeal
        └── Set magnitude: LifestealAmount
  └── Apply Spec to Self (Attacker)
```

---

## Executions (Custom Damage Calculations)

### What Are Executions?

Executions are C++ classes that define **how** damage is calculated when applied to meta-attributes.

### When to Create Custom Executions

- You need armor/mitigation calculations
- You need damage multipliers
- You need shields that absorb damage
- You need conditional damage (e.g., backstab bonus)

### Creating an Execution

1. Create a C++ class inheriting `UGameplayEffectExecutionCalculation`
2. Override `Execute_Implementation`
3. Implement your calculation logic
4. Reference the execution in your GameplayEffect

**Example: Damage with Armor Mitigation**

```cpp
void UMyraDamageExecution::Execute_Implementation(...)
{
    // Get attacker's AttackPower
    float AttackPower = GetNumericAttribute(AttackPowerAttribute, Spec.GetEffectContext());
    
    // Get target's Defense
    float Defense = GetNumericAttribute(DefenseAttribute, Spec.GetDefiningAttributes());
    
    // Calculate damage with armor reduction
    float Mitigation = Defense / (Defense + 100.0);
    float FinalDamage = AttackPower * (1.0f - Mitigation);
    
    // Apply to health
    OutExecutionOutput.AddOutputModifier(
        FGameplayModifierEvaluatedData(
            HealthAttribute,
            EGameplayModOp::Additive,
            -FinalDamage
        )
    );
}
```

> **Note**: Custom executions require C++ knowledge and project recompilation.

---

## Testing Damage and Healing

### Debug Commands

```
showdebug abilitysystem
```

### Manual Testing

1. Spawn two characters (attacker and target)
2. Trigger the damage ability
3. Check target's Health attribute before and after
4. Verify the damage amount matches expectations

### Print Debug Info

```
(Apply Damage)
  └── Print String: "Applied X damage. Health: Y → Z"
```

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Damage not applying | Effect not applied to target | Verify target ASC is correct |
| Healing not working | Wrong attribute modified | Use `Healing` or `Health` directly |
| Damage too high/low | Wrong magnitude | Check modifier values |
| DoT not ticking | Wrong duration settings | Set Duration and Period correctly |
| Execution not running | Execution not assigned to effect | Link execution in GameplayEffect |

---

## Best Practices

✅ **Do**:
- Use `Damage` and `Healing` meta-attributes for modularity
- Keep damage values balanced and tested
- Use attribute-based scaling for dynamic damage
- Test damage in multiplayer (server authority)
- Provide visual/audio feedback on damage

❌ **Don't**:
- Hardcode damage values in abilities
- Apply damage to `Health` directly (unless intentional)
- Forget to set effect duration for DoTs
- Ignore server-client damage replication
- Mix damage types without clear separation

---

## Next Steps

- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
- 💀 [Triggering Death Properly](16-Triggering-Death-Properly)
- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
