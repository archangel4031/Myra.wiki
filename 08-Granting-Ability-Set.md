# 08 - Granting the Ability Set

This page covers how to grant ability sets to characters using the Myra Ability System Component (ASC).

---

## Overview

Granting an AbilitySet is the process of:

1. **Giving abilities** to a character (making them available for activation)
2. **Spawning attribute sets** required by those abilities
3. **Applying gameplay effects** that come with the loadout

This is done through the `GrantAbilitySet` function on `MyraAbilitySystemComponent`.

---

## When to Grant Ability Sets

### Correct Timing

| When | Where | Notes |
|------|-------|-------|
| **After ASC initialization** | PlayerState `BeginPlay` (server) | Most common for players |
| **On class change** | After class swap logic | Remove old set, grant new set |
| **On level up** | After level-up logic | Grant new abilities as rewards |
| **On loadout change** | After inventory/equip change | Dynamic loadout swaps |

### Wrong Timing

❌ **Before ASC is initialized** → Abilities won't be granted  
❌ **On client (for multiplayer)** → Only server should grant; it replicates  
❌ **In Character constructor** → Too early; PlayerState may not exist yet  

---

## Step 1: Get the ASC

You need a reference to the `MyraAbilitySystemComponent`.

### From PlayerState (Recommended for Multiplayer)

```
PlayerState Blueprint (Server)
  └── Get MyraAbilitySystemComponent (already available)
```

### From Character (If ASC is on PlayerState)

```
Character Blueprint
  └── Get Player State
  └── Cast to BP_MyraPlayerState
  └── Get MyraAbilitySystemComponent
```

> **Best Practice**: Cache the ASC reference in `BeginPlay` to avoid repeated casts.

---

## Step 2: Call GrantAbilitySet

### Function Signature

```
GrantAbilitySet(AbilitySet: MyraAbilitySet)
```

### Blueprint Example

```
Event BeginPlay (Server)
  └── (ASC initialization)
  └── Grant Ability Set
        └── Ability Set: DA_AbilitySet_PlayerCombat
```

### Granting Multiple Sets

```
Event BeginPlay (Server)
  └── (ASC initialization)
  └── Grant Ability Set: DA_AbilitySet_PlayerCombat
  └── Grant Ability Set: DA_AbilitySet_PlayerMovement
  └── Grant Ability Set: DA_AbilitySet_PlayerPassives
```

---

## Server vs Client Considerations

### Server Authority

**Always grant ability sets on the server**:

```
BeginPlay
  └── Is Server? → Yes
        └── Grant Ability Set
```

### Replication

When granted on the server, the following **replicate to clients**:

- ✅ Granted abilities (available for activation)
- ✅ Attribute values (sync to clients)
- ✅ Applied effects (cooldowns, buffs, etc.)

### What Doesn't Replicate

- ❌ Input bindings (must be set up on each client separately)
- ❌ Server-only effects (if marked as such)

---

## Step 3: Verify the Grant

After granting, verify that abilities and attributes are available.

### Check Granted Abilities

```
Has Ability (AbilityClass) → Returns true if ability is granted
```

### Check Attributes

```
Get Numeric Attribute (AttributeName) → Returns current value
```

**Example**:
```
Get Numeric Attribute: Health
  └── Should return initialized value (not 0)
```

---

## Removing Ability Sets

You may need to remove an AbilitySet (e.g., class change, death, loadout swap).

### Function

```
Remove Ability Set(AbilitySet: MyraAbilitySet)
```

### Behavior

When you remove an AbilitySet:

- ✅ Granted abilities are **removed**
- ✅ Attribute sets may be **removed** (depends on implementation)
- ✅ Applied effects may be **cleared** (depends on implementation)

> **Warning**: Removing an AbilitySet can have cascading effects. Test thoroughly.

### Example: Class Change

```
(Class Change Triggered)
  └── Remove Ability Set: DA_AbilitySet_WarriorKit
  └── Grant Ability Set: DA_AbilitySet_MageKit
  └── Update UI (new abilities, new stats)
```

---

## Conditional Granting

You may want to grant abilities only if certain conditions are met.

### Example: Level Check

```
BeginPlay (Server)
  └── Get Player Level
  └── Branch: Level >= 5?
        ├─ Yes → Grant Ability Set: DA_AbilitySet_AdvancedCombat
        └─ No → (Skip)
```

### Example: Unlock Check

```
(Ability Unlocked?)
  └── Branch: HasUnlocked("Fireball")?
        ├─ Yes → Grant Ability Set: DA_AbilitySet_Fireball
        └─ No → (Skip)
```

---

## Complete Setup Flow

```
Server: PlayerState BeginPlay
  └── 1. Initialize ASC
  └── 2. Set replication mode (if needed)
  └── 3. Spawn default attribute sets
  └── 4. Apply starting gameplay effects
  └── 5. Grant Ability Sets:
        ├── DA_AbilitySet_PlayerCombat
        ├── DA_AbilitySet_PlayerMovement
        └── DA_AbilitySet_PlayerPassives
  └── 6. Notify clients (replication handles this)
  └── 7. Update UI (on client)
```

---

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Granting on client | Abilities not replicated to server | Grant on server only |
| Granting too early | ASC not initialized yet | Grant after ASC init in BeginPlay |
| Not checking ownership | Wrong player gets abilities | Use `GetOwner()` to verify |
| Forgetting to remove old set | Duplicate abilities on class change | Remove old set before granting new one |
| No verification | Silent failures | Check attributes/abilities after grant |

---

## Debugging Ability Grants

### Check ASC State

Use debug commands or print the ASC state:

```
Print ASC State
  └── Granted Abilities: [list]
  └── Active Attribute Sets: [list]
  └── Active Effects: [list]
```

### Console Commands

```
showdebug abilitysystem
```

### Manual Verification

```
Get Granted Abilities
  └── For Each Ability
        └── Print Ability Name
```

---

## Best Practices

✅ **Do**:
- Grant on the server only
- Grant after ASC initialization
- Verify abilities and attributes after granting
- Cache the ASC reference
- Use multiple AbilitySets for modular loadouts
- Handle class/loadout changes cleanly

❌ **Don't**:
- Grant on the client
- Grant before ASC is ready
- Forget to remove old sets when swapping
- Hardcode ability grants; use data-driven approaches
- Ignore replication issues

---

## Next Steps

- 🎯 [Binding Input to Abilities](09-Binding-Input-to-Abilities)
- 🔗 [Linking PlayerState and Character](12-Linking-PlayerState-Character)
- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
