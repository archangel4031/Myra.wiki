# 05 - Recommended Setup: Multiplayer PlayerState ASC

This page covers the **recommended multiplayer-ready setup** with the Ability System Component (ASC) living on the **PlayerState**.

---

## Why PlayerState?

In multiplayer games, the **PlayerState** is the correct location for the ASC because:

| Reason | Explanation |
|--------|-------------|
| **Persistence** | PlayerState persists across pawn deaths and respawns, unlike the Character/Pawn |
| **Ownership** | PlayerState is owned by the PlayerController, making it the logical place for player-specific data |
| **Replication** | PlayerState replicates to all clients, enabling proper synchronization |
| **Lyra Pattern** | This follows Epic's Lyra Starter Game architecture |

### When NOT to Use PlayerState

- **Single-player only**: You can put ASC directly on the Character for simplicity
- **AI characters**: Put ASC on the Character itself (see [Single-Player AI Setup](14-Single-Player-AI-Setup))

---

## Step-by-Step Setup

### Step 1: Create a MyraPlayerState-Based PlayerState

1. In the Content Browser, right-click → **Blueprint Class**
2. Search for and select `MyraPlayerState` as the parent class
3. Name it `BP_MyraPlayerState` (or your project's naming convention)
4. Open the Blueprint

### Step 2: Verify the ASC

Your `BP_MyraPlayerState` should already have:

- ✅ `MyraAbilitySystemComponent` (inherited from parent)
- ✅ Default attribute set spawning logic
- ✅ Ability granting functions

**No additional setup required** on the PlayerState itself.

### Step 3: Configure the GameMode

1. Open your **GameMode** Blueprint (or create one based on `GameModeBase`)
2. In the **Details** panel, find **Classes**
3. Set **Player State Class** to `BP_MyraPlayerState`

```
GameMode
  └── Classes
        └── Player State Class: BP_MyraPlayerState
```

### Step 4: Initialize the ASC

In your **PlayerState** Blueprint's `BeginPlay` or a dedicated initialization function:

**Event Graph (Server-only execution)**:

```
Event BeginPlay (Server)
  → Get MyraAbilitySystemComponent
  → Call InitializeAbilitySystem()
  → Spawn starting attribute sets
  → Apply starting gameplay effects
```

> **Important**: ASC initialization must happen on the **server**. Use `Is Server?` branch if needed.

### Step 5: Grant Ability Sets

After initialization, grant ability sets to the player:

```
After ASC Initialization (Server)
  → Get MyraAbilitySystemComponent
  → Call GrantAbilitySet(AbilitySetDataAsset)
```

**Example**:
```
GrantAbilitySet(DA_AbilitySet_PlayerCombat)
GrantAbilitySet(DA_AbilitySet_PlayerMovement)
```

---

## Replication Mode Configuration

Myra defaults to **Mixed** replication mode, which is correct for most multiplayer scenarios.

### Replication Modes

| Mode | Use Case | Description |
|------|----------|-------------|
| **Full** | Single-player | Everything replicates immediately |
| **Mixed** (Default) | Multiplayer | Important data replicates, rest stays server-only |
| **Minimal** | Large-scale multiplayer | Only critical data replicates |

### To Change Replication Mode

In your **PlayerState** Blueprint, before ASC initialization:

```
Set Replication Mode
  → Call MyraAbilitySystemComponent->SetReplicationMode(Mode)
  → Then initialize the ASC
```

> **Warning**: Changing replication mode after initialization may cause issues. Set it **before** initialization.

---

## Character Accessing the ASC

Your **Character** needs to access the ASC on the PlayerState to:

- Activate abilities
- Read attributes
- Apply effects

### Getting the ASC from Character

**In Character Blueprint**:

```
Get Myra ASC from PlayerState:
  → Get Player State
  → Cast to BP_MyraPlayerState
  → Get MyraAbilitySystemComponent
```

### Caching the Reference

For performance, cache the ASC reference:

```
Event BeginPlay (Character)
  → Get Player State
  → Cast to BP_MyraPlayerState
  → Store MyraAbilitySystemComponent in a variable
```

> **Best Practice**: Cache the reference once in `BeginPlay`, then reuse the variable.

---

## Complete Setup Flow

```
Game Start
  └── GameMode creates PlayerState (BP_MyraPlayerState)
        └── PlayerState BeginPlay (Server)
              ├── Initialize ASC
              ├── Set replication mode (if not default)
              ├── Spawn attribute sets
              ├── Apply starting effects
              └── Grant ability sets
                    └── Abilities available for activation

Character Spawns
  └── Character BeginPlay
        └── Cache ASC reference from PlayerState
              └── Ready to activate abilities and read attributes
```

---

## Common Pitfalls

| Problem | Cause | Solution |
|---------|-------|----------|
| ASC is null on client | Not checking server authority | Initialize on server, let it replicate |
| Abilities not granted | Granting before ASC init | Grant **after** ASC initialization |
| Character can't access ASC | Wrong cast or timing | Cache reference after PlayerState exists |
| Attributes show 0 | Attribute set not spawned | Call `SpawnAttributeSet` before reading |
| Replication issues | Wrong mode selected | Use Mixed mode for multiplayer |

---

## Best Practices

✅ **Do**:
- Initialize ASC on the server only
- Grant ability sets after initialization
- Cache ASC reference in Character
- Use `Is Server?` checks for server-only logic
- Handle player restarts and pawn swaps

❌ **Don't**:
- Initialize ASC on the client
- Grant abilities before ASC is ready
- Access ASC in Character constructor (too early)
- Forget to set PlayerState class in GameMode
- Change replication mode after initialization

---

## Next Steps

- ⚔️ [Creating Abilities](06-Creating-Abilities)
- 📦 [Creating an Ability Set](07-Creating-Ability-Set)
- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
