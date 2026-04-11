# 04 - Core Concepts in Plain Language

This page explains Myra's architecture using plain language, avoiding heavy programming jargon where possible.

---

## What Is GAS?

**Gameplay Ability System (GAS)** is Epic's framework for building ability-driven games (RPGs, MOBAs, shooters, etc.). It handles:

- **Abilities**: What characters can do (fireball, dash, heal)
- **Attributes**: Character stats (health, mana, stamina)
- **Effects**: Things that change attributes (damage, healing, buffs)
- **Tags**: Labels for categorizing game state

Myra is a **helper layer** that makes GAS easier to set up and use.

---

## Core Components

### 1. Ability System Component (ASC)

**What it is**: The brain of GAS. Every character that uses GAS needs one.

**Myra's version**: `UMyraAbilitySystemComponent`

**What it does**:
- Grants and removes abilities
- Applies and removes effects
- Tracks attribute values
- Listens for attribute changes
- Handles ability activation and cancellation

**Analogy**: Think of the ASC as a character's **ability manager**. It knows what abilities they have, what their stats are, and handles all the bookkeeping.

---

### 2. Attribute Set

**What it is**: A container for character stats.

**Myra's version**: `UMyraAttributeSet` (includes Health, Mana, Stamina by default)

**What it does**:
- Stores numeric values (Health = 100, Mana = 50, etc.)
- Clamps values between min and max (Health can't exceed MaxHealth)
- Notifies the game when values change

**Analogy**: Think of an AttributeSet as a **character sheet** in a tabletop RPG. It lists all the stats and their current values.

#### Meta-Attributes

`Damage` and `Healing` are special attributes used for calculations:

1. You apply a GameplayEffect that modifies `Damage`
2. An **Execution** (calculation rule) converts Damage into Health reduction
3. You never display `Damage` in the UI; you display `Health`

---

### 3. Gameplay Ability

**What it is**: A single action a character can perform.

**Myra's version**: `UMyraGameplayAbility`

**What it does**:
- Defines activation behavior (on press, on hold, on release)
- Checks costs (does the character have enough mana?)
- Checks cooldowns (can the ability be used right now?)
- Executes the ability logic
- Ends and cleans up

**Analogy**: Think of an ability as a **move** in a fighting game. It has a cost, a cooldown, and an effect.

---

### 4. Ability Set

**What it is**: A Data Asset that groups abilities, effects, and attribute sets together.

**Myra's version**: `UMyraAbilitySet`

**What it does**:
- Grants multiple abilities at once
- Applies starting effects (e.g., initial attribute values)
- Spawns additional attribute sets if needed
- Simplifies character loadouts

**Analogy**: Think of an AbilitySet as a **class kit** in an RPG. A "Warrior Kit" gives you sword abilities, high health, and armor proficiencies all at once.

---

### 5. Gameplay Effect

**What it is**: A modular change to attributes.

**Types**:
- **Instant**: Applies immediately (take 10 damage)
- **Duration**: Applies over time (poison for 5 seconds)
- **Infinite**: Constant modifier while active (aura buff)

**What it does**:
- Modifies attributes (reduce Health, increase Speed)
- Applies tags (adds "Burning" tag while active)
- Can trigger other effects on application

**Analogy**: Think of a GameplayEffect as a **potion or spell**. It changes your stats temporarily or permanently.

---

### 6. Character Data (Optional)

**What it is**: A Data Asset defining a character's configuration.

**Myra's version**: `UMyraCharacterData`

**What it does**:
- Specifies mesh and animation blueprint
- Defines starting ability sets
- Sets initial attribute values
- Configures movement speed

**Analogy**: Think of CharacterData as a **character blueprint** that says "this character uses this model, these abilities, and starts with these stats."

---

### 7. Attribute Definition (Editor Tool)

**What it is**: An editor-only asset for defining custom attribute sets.

**Myra's version**: `UMyraAttributeDefinition`

**What it does**:
- Lets you design attribute sets visually
- Runs the wizard to generate C++ code
- You compile the project to use the new attributes

**Analogy**: Think of this as a **class designer** that writes the code for you.

---

## How It All Fits Together

```
Player
  └── PlayerState (contains ASC)
        ├── AbilitySet: "Warrior Kit"
        │     ├── Abilities: [Slash, Block, Charge]
        │     ├── Effects: [Starting Stats, Passive Buffs]
        │     └── AttributeSets: [CombatAttributes]
        │
        └── AttributeSets
              ├── MyraAttributeSet [Health, Mana, Stamina]
              └── CombatAttributes [Attack, Defense]
```

### Flow of a Typical Ability

1. **Player presses a button** → Input triggers ability
2. **ASC checks**: Does the character have this ability granted?
3. **Ability checks**: Is it off cooldown? Does the character have enough mana?
4. **If yes**: Ability activates, runs its logic
5. **Ability applies effects**: Damage, healing, buffs, etc.
6. **Ability ends**: Cooldown starts, mana is deducted

---

## Replication Modes

GAS supports different replication modes for multiplayer:

| Mode | When to Use | Description |
|------|-------------|-------------|
| **Full** | Single-player | Everything replicates immediately |
| **Mixed** | Multiplayer (recommended) | Important data replicates, rest stays server-only |
| **Minimal** | Large-scale multiplayer | Only critical data replicates |

Myra defaults to **Mixed** for multiplayer readiness.

---

## Next Steps

- 🛠️ Set up the [Recommended Multiplayer PlayerState ASC](05-Recommended-Setup-Multiplayer-PlayerState)
- ⚔️ Learn [Creating Abilities](06-Creating-Abilities)
- 📦 Understand [Ability Sets](07-Creating-Ability-Set)
