# 01 - What This Plugin Is For

**Author/Revision:** Malik Sahab | Edited Apr 3, 2026

---

## Overview

Myra is a **helper layer** on top of Unreal's Gameplay Ability System (GAS). It is designed so you can do most setup in **Blueprint** and **Data Assets** instead of hand-writing the usual GAS boilerplate code.

The plugin accelerates your workflow by providing ready-made base classes, automated code generation, and sensible defaults that follow Lyra-inspired best practices.

---

## What the Plugin Provides

### Core Classes

| Class | Purpose |
|-------|---------|
| `UMyraAbilitySystemComponent` | A ready-made ASC subclass with convenience functions for granting abilities, applying effects, and reading attributes |
| `UMyraAttributeSet` | Default attribute set containing Health, MaxHealth, Mana, MaxMana, Stamina, MaxStamina, Damage, and Healing |
| `UMyraGameplayAbility` | Base class for gameplay abilities with activation policies, input handling, and cost/cooldown helpers |
| `UMyraAbilitySet` | Data asset for granting groups of abilities, effects, and attribute sets together |

### Optional Workflows

| Component | Purpose |
|-----------|---------|
| **PlayerState Setup** | Optional multiplayer-ready architecture with ASC on PlayerState |
| **Character Data Workflow** | Optional system for defining character configurations via Data Assets |
| **Pawn Extension Component** | Component for applying character data to pawns |

### Editor Tools

| Tool | Purpose |
|------|---------|
| **Attribute Set Wizard** | Editor wizard that generates native C++ AttributeSet classes from your definitions |

---

## What Myra Does NOT Do

### Important Limitations

❌ **Myra does not eliminate C++ entirely**
- Custom attribute sets are still native C++ classes in Unreal
- Myra helps by **generating that code for you**, but you still have to **compile the project** after generation

❌ **Myra is not a complete game framework**
- It's a GAS helper, not a full game template
- You still need to implement your game-specific logic

❌ **Myra does not replace GAS knowledge**
- Understanding GAS fundamentals is still important
- See the [tutorial series](https://www.youtube.com/playlist?list=PLeEXbS_TaXrAbfoPYSNROqe1fDQfQHTfo) for learning GAS

---

## Who Is This For?

✅ **Beginners to GAS** who want to avoid boilerplate  
✅ **Prototype developers** who need fast setup  
✅ **Solo developers** following Lyra patterns  
✅ **Teams** who want consistent GAS architecture  

---

## Who Should Look Elsewhere?

❌ Developers needing a **production-ready, stable** GAS solution (use official Lyra instead)  
❌ Teams requiring **extensive customization** beyond Myra's architecture  
❌ Projects targeting **Unreal Engine versions below 5.7**  

---

## Next Steps

- 📖 Read [Before You Start](02-Before-You-Start) for prerequisites
- 🧠 Understand [Core Concepts](04-Core-Concepts) of Myra's architecture
- 🚀 Jump to the [Quick Start Guide](Quick-Start) if you're ready to build
