# 02 - Before You Start

Before diving into MyraStarter, make sure you have the following prerequisites in place.

---

## Engine and Project Setup

### Required

- ✅ **Unreal Engine 5.7** installed and configured
- ✅ **MyraStarter** project downloaded and opened
- ✅ **Visual Studio** (or Rider) with C++ toolchain installed
- ✅ **Basic Unreal Editor navigation** knowledge

### Recommended

- 📚 Watch the [GAS Tutorial Series](https://www.youtube.com/playlist?list=PLeEXbS_TaXrAbfoPYSNROqe1fDQfQHTfo) before starting
- 🎮 Familiarity with Blueprint scripting
- 🔧 Understanding of how to compile C++ projects in Unreal

---

## Knowledge Prerequisites

### Must Know

| Concept | Why It Matters |
|---------|----------------|
| **Gameplay Ability System Basics** | Myra is a wrapper around GAS; understanding ASC, Abilities, Attributes, and Effects is essential |
| **Unreal's Networking Model** | GAS relies on replication; knowing Actor ownership and replication modes helps debug issues |
| **Data Assets** | Myra uses Data Assets extensively for configuration |

### Helpful But Not Required

| Concept | Why It Helps |
|---------|--------------|
| **Lyra Starter Game** | Myra is inspired by Lyra; knowing Lyra patterns helps understand design choices |
| **Gameplay Tags** | Used for ability activation, costs, and cooldowns |
| **Input Mapping Context (IMC)** | Modern UE5 input system used by Myra |

---

## Project Structure Overview

```
MyraStarter/
├── Config/
│   └── DefaultEngine.ini          # Engine configuration
├── Content/
│   └── Myra/                      # Myra plugin content
│       ├── Abilities/             # Gameplay Ability classes
│       ├── AbilitySets/           # Ability Set data assets
│       ├── Attributes/            # Attribute Set definitions
│       ├── Effects/               # Gameplay Effects
│       └── Player/                # PlayerState and related classes
├── Plugins/
│   └── Myra/                      # Myra plugin (if included)
└── Source/
    └── MyraStarter/               # Project C++ source
```

---

## First Steps Checklist

- [ ] Open MyraStarter in Unreal Engine 5.7
- [ ] Verify the editor loads without errors
- [ ] Check that GameplayAbilities plugin is enabled (**Edit > Plugins**)
- [ ] Build the project in your IDE to ensure all classes are compiled
- [ ] Watch at least the first 3 videos of the [GAS tutorial series](https://www.youtube.com/playlist?list=PLeEXbS_TaXrAbfoPYSNROqe1fDQfQHTfo)
- [ ] Read the [Core Concepts](04-Core-Concepts) page

---

## Understanding the Alpha State

> ⚠️ **Myra is in alpha**. This means:
> - APIs may change without notice
> - Documentation may be incomplete
> - Bugs are expected and should be reported
> - **Not suitable for production use**

### What This Means for You

- Use this project for **learning and experimentation**
- **Back up your work** frequently
- **Report issues** on the [GitHub Issues page](https://github.com/archangel4031/Myra/issues)
- Be prepared for **breaking changes** in future updates

---

## Setting Expectations

### What You'll Learn

- How to set up GAS quickly using Myra helpers
- Creating and managing abilities with Blueprints
- Building attribute-driven systems (health, mana, stamina)
- Implementing damage and healing effects
- Wiring input to abilities
- Reading attributes for UI updates

### What You Won't Find

- Complete multiplayer networking code
- Advanced AI behavior trees
- Full game templates
- Production-ready error handling

---

## Next Steps

- 🧠 Read [Important Current Behavior](03-Important-Current-Behavior) to understand plugin quirks
- 📖 Dive into [Core Concepts](04-Core-Concepts) for architecture overview
- 🚀 Follow the [Quick Start Guide](Quick-Start) for a fast setup
