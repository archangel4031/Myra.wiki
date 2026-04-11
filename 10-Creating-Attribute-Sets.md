# 10 - Creating and Using Attribute Sets

This page covers how to create custom attribute sets using the Myra attribute definition system and wizard.

---

## When to Create Custom Attribute Sets

### Use the Base MyraAttributeSet If:

- You only need Health, Mana, and Stamina
- Your game is simple (basic HP/MP system)
- You're prototyping quickly

### Create Custom Attribute Sets If:

- You need combat stats (Attack, Defense, CritChance)
- You need custom resources (Rage, Focus, Energy)
- You need derived stats (Armor, Magic Resist)
- You want organized, modular attributes

---

## Step 1: Create a MyraAttributeDefinition

1. In the Content Browser, right-click → **Miscellaneous > MyraAttributeDefinition** (or find it under Myra plugin assets)
2. Name it (e.g., `AttrDef_Combat`, `AttrDef_Movement`)
3. Double-click to open the Attribute Definition editor

> **Note**: This is an **editor-only asset**. It's used to generate C++ code, not used at runtime.

---

## Step 2: Define Attributes

In the Attribute Definition editor, add attributes:

### Attribute Name Rules

| Rule | Valid | Invalid |
|------|-------|---------|
| Only alphabets and numbers | `Health`, `MaxMana`, `Stamina2` | `Max Health`, `Attack-Power` |
| Cannot start with a number | `Health1`, `Mana2` | `1stAttribute`, `2ndStat` |
| No spaces or special characters | `AttackPower`, `CritChance` | `Attack Power`, `Crit_Chance` |

> **Warning**: The plugin will **ignore invalid attribute names**.

### Adding Attributes

1. In the **Attributes** array, click `+`
2. Enter the attribute name (e.g., `AttackPower`)
3. Repeat for each attribute

### Example: Combat Attributes

```
AttrDef_Combat
  └── Attributes:
        ├── AttackPower
        ├── Defense
        ├── MagicPower
        ├── MagicResist
        ├── CritChance
        └── CritDamage
```

### Example: Movement Attributes

```
AttrDef_Movement
  └── Attributes:
        ├── MovementSpeed
        ├── JumpHeight
        └── SprintStaminaCost
```

---

## Step 3: Run the Attribute Set Wizard

1. In the **MyraAttributeDefinition** asset, find and click **Run Wizard** (or similar button)
2. Configure the wizard options:
   - **Output Location**: Where to save the generated C++ files
   - **Class Name**: Name for the generated class (e.g., `MyraCombatAttributes`)
   - **Create Max Attributes**: Optionally create `MaxAttribute` for clamping (e.g., `MaxAttackPower`)

3. Click **Generate**

### Generated Files

The wizard creates:

```
Source/YourProject/
  └── MyraCombatAttributes.h
  └── MyraCombatAttributes.cpp
```

---

## Step 4: Review the Generated Code

### Header File Example

```cpp
#pragma once

#include "CoreMinimal.h"
#include "MyraAttributeSet.h"
#include "MyraCombatAttributes.generated.h"

UCLASS()
class YOURPROJECT_API UMyraCombatAttributes : public UMyraAttributeSet
{
    GENERATED_BODY()

public:
    UMyraCombatAttributes();

    // Attack Power
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData AttackPower;

    // Defense
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData Defense;

    // Magic Power
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData MagicPower;

    // Magic Resist
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData MagicResist;

    // Crit Chance
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData CritChance;

    // Crit Damage
    UPROPERTY(BlueprintReadWrite, Category = "Combat")
    FGameplayAttributeData CritDamage;
};
```

> **Note**: Do not manually edit the generated code unless you know what you're doing.

---

## Step 5: Compile the Project

**This is required** for the new attribute set to work.

### Steps:

1. Close the Unreal Editor (recommended)
2. Open your IDE (Visual Studio / Rider)
3. Build the project in **Development Editor** configuration
4. Wait for compilation to complete successfully
5. Reopen the Unreal Editor

### Compilation Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Can't find includes | Wrong output location | Check wizard output path |
| Syntax errors | Invalid attribute names | Follow naming rules |
| Linker errors | Module not updated | Regenerate project files |

---

## Step 6: Create a Blueprint Class

1. In the Content Browser, right-click → **Blueprint Class**
2. Search for and select your new attribute set class (e.g., `MyraCombatAttributes`)
3. Name it (e.g., `BP_CombatAttributes`)
4. Open the Blueprint to verify it compiled correctly

---

## Step 7: Spawn the Attribute Set

### Via AbilitySet (Recommended)

In your **MyraAbilitySet** Data Asset:

```
Attribute Sets [
  BP_CombatAttributes
]
```

When the AbilitySet is granted, the attribute set is spawned automatically.

### Manual Spawning

If not using an AbilitySet:

```
(On ASC, Server)
  └── Spawn Attribute Set: BP_CombatAttributes
```

---

## Step 8: Initialize Attribute Values

Create a **GameplayEffect** to initialize the attributes:

1. Right-click → **GameplayEffect**
2. Name it (e.g., `GE_InitializeCombatStats`)
3. In the GameplayEffect:

```
Modifiers:
  ├── AttackPower: Add 50.0
  ├── Defense: Add 20.0
  ├── MagicPower: Add 30.0
  ├── MagicResist: Add 15.0
  ├── CritChance: Add 5.0
  └── CritDamage: Add 50.0
```

4. Apply this effect when granting the AbilitySet (see [Granting the Ability Set](08-Granting-Ability-Set))

---

## Reading Custom Attributes

Use the same methods as base attributes:

```
Get Numeric Attribute: AttackPower
  └── Returns: 50.0
```

For UI updates, listen for attribute changes (see [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)).

---

## Meta Attributes

### What Are Meta Attributes?

`Damage` and `Healing` are **meta attributes** included in the base `MyraAttributeSet`:

- They are **not displayed in UI**
- Effects modify these values
- **Executions** convert them into Health changes
- They facilitate the damage/healing pipeline

### Should You Create Custom Meta Attributes?

Generally, **no**. Use `Damage` and `Healing` for most cases. Only create custom meta attributes if you need separate calculation pipelines (e.g., shield damage vs health damage).

---

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Attributes show 0 | Attribute set not spawned | Grant via AbilitySet or spawn manually |
| Can't find attribute class | Not compiled | Rebuild project |
| Invalid attribute name | Spaces/numbers at start | Follow naming rules |
| Wizard doesn't run | Editor asset not found | Verify plugin is loaded |
| Attribute not replicating | Wrong replication mode | Use Mixed mode for multiplayer |

### Mac Users Only

You will need to manually add `NetCore` to `PublicDependencyModuleNames` array in **YourProject.Build.cs** file.

Refer to [this issue](https://github.com/archangel4031/Myra/issues/1) for more information.

---

## Best Practices

✅ **Do**:
- Follow attribute naming rules strictly
- Group related attributes in separate sets
- Use the wizard for code generation
- Compile after generating new attribute sets
- Initialize attributes with GameplayEffects
- Test attributes in multiplayer

❌ **Don't**:
- Use spaces or special characters in names
- Start names with numbers
- Manually edit generated code (unless necessary)
- Forget to compile after code generation
- Mix unrelated attributes in one set
- Ignore replication issues

---

## Next Steps

- 💥 [Creating Damage and Healing Effects](11-Creating-Damage-Healing-Effects)
- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
- 🎁 [Granting the Ability Set](08-Granting-Ability-Set)
