# 🚀 Quick Start Guide

Get up and running with MyraStarter and GAS in under 10 minutes. This guide walks you through a minimal working setup for a single-player character with health, an ability, and input binding.

---

## Prerequisites

- **Unreal Engine 5.7** installed
- **MyraStarter** project opened in the editor
- Basic understanding of Unreal Editor navigation
- (Recommended) Familiarity with [Gameplay Ability System concepts](https://github.com/archangel4031/Myra/wiki/04-%E2%80%90-Core-Concepts-in-Plain-Language)

---

## Step 1: Verify Plugin is Loaded

1. Open the editor
2. Go to **Edit > Plugins**
3. Search for "GameplayAbilities" - ensure it's enabled
4. The Myra plugin classes should already be available in the Blueprint class browser

---

## Step 2: Set Up Your Player State

For multiplayer-ready GAS setup, the Ability System Component (ASC) should live on the **PlayerState**:

1. In the Content Browser, navigate to `Content/Myra/Player`
2. Find or create a **PlayerState** Blueprint that inherits from `MyraPlayerState`
3. Open your **GameModeBase** Blueprint
4. Set the **Player State Class** to your new Myra PlayerState

---

## Step 3: Create a Simple Ability

1. Right-click in Content Browser → **Blueprint Class**
2. Parent class: `MyraGameplayAbility`
3. Name it `GA_Fireball` (or your choice)

4. Open the Blueprint and:
   - Set **Activation Policy** to `OnInputTriggered`
   - In the **Event Graph**, override `ActivateAbility`
   - Add your ability logic (e.g., spawn a projectile, apply damage)
   - Call `EndAbility` when complete

---

## Step 4: Create an Ability Set

1. Right-click → **Miscellaneous > Data Asset**
2. Select class: `MyraAbilitySet`
3. Name it `AS_PlayerAbilities`

4. Open the Data Asset and:
   - Under **Granted Abilities**, add your `GA_Fireball` class
   - Set **Input Action** to your desired input action
   - Configure any additional abilities or effects

---

## Step 5: Grant the Ability Set

In your **PlayerState** or **Character** Blueprint's `BeginPlay`:

```
Event BeginPlay
  → Get Ability System Component
  → Call GrantAbilitySet(AS_PlayerAbilities)
```

> **Note**: If using PlayerState-based ASC, ensure the ASC is initialized before granting sets.

---

## Step 6: Set Up Input

1. Go to **Edit > Project Settings > Input**
2. Create an **Action Mapping** (e.g., "IA_Fireball")
3. Bind it to a key (e.g., Left Mouse Button)

4. In your **PlayerController** or **Character**:
   - Ensure input is enabled
   - The MyraAbilitySet will automatically bind to the ASC when granted

---

## Step 7: Test Your Ability

1. Place your character in the level
2. Press **Play**
3. Press the bound key
4. Check the **Output Log** for ability activation messages

---

## Optional: Add Health Attributes

1. Create an **Attribute Set** using the Myra Attribute Helper Wizard:
   - Right-click → `MyraAttributeDefinition`
   - Add attributes: `Health`, `MaxHealth`
   - Run the wizard to generate C++ code
   - Compile your project

2. Create a **GameplayEffect** for initial attributes:
   - Right-click → **GameplayEffect**
   - Add `Health` and `MaxHealth` with starting values
   - Apply this effect when granting the ability set

---

## Next Steps

Now that you have a basic setup working:

- ✅ [Learn the Core Concepts](04-Core-Concepts)
- ✅ [Set Up Multiplayer PlayerState ASC](05-Recommended-Setup-Multiplayer-PlayerState)
- ✅ [Create Damage and Healing Effects](11-Creating-Damage-Healing-Effects)
- ✅ [Read Attributes for UI](15-Reading-Attributes-Updating-UI)
- ✅ [Follow the Beginner Workflow](18-Suggested-Beginner-Workflow)

---

## Common Quick Issues

| Problem | Solution |
|---------|----------|
| Ability doesn't activate | Check input binding and ASC replication mode |
| Can't find Myra classes | Ensure plugin is loaded and project is compiled |
| Attributes show 0 | Verify AttributeSet is spawned and initialized |
| Ability ends immediately | Make sure `EndAbility` isn't called prematurely |

---

## Need Help?

- 📖 Read the full [Troubleshooting Guide](17-Troubleshooting)
- 💬 [Join the Discord](https://discord.gg/nfkTafPJKK)
- 🐛 [Report Issues on GitHub](https://github.com/archangel4031/Myra/issues)
