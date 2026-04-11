# 12 - Linking the Player State and Character Correctly

This page covers how to properly connect your Character to the PlayerState's Ability System Component (ASC) in a multiplayer-ready architecture.

---

## Why This Matters

In the recommended setup:

- **PlayerState** owns the ASC (persists across deaths, replicates properly)
- **Character** is the visual representation (can die and respawn)

The Character needs to **access** the ASC to:
- Activate abilities
- Read attributes
- Apply effects
- Listen for attribute changes

---

## Step 1: Understand the Architecture

```
PlayerController
  └── Owns PlayerState (BP_MyraPlayerState)
        └── Contains MyraAbilitySystemComponent
              ├── Attribute Sets
              ├── Granted Abilities
              └── Active Effects

Pawn/Character (BP_MyraCharacter)
  └── Visual representation
  └── Needs ASC reference to interact with GAS
```

### Key Points

| Component | Responsibility |
|-----------|----------------|
| **PlayerState** | ASC ownership, ability granting, attribute storage |
| **Character** | Movement, animation, input handling, visual feedback |
| **PlayerController** | Input routing, high-level player commands |

---

## Step 2: Cache the ASC Reference

### In Character Blueprint

**Event BeginPlay**:

```
Event BeginPlay
  └── Get Player State
  └── Cast to BP_MyraPlayerState
  └── Get MyraAbilitySystemComponent
  └── Store in Variable: CachedASC
```

### Variable Setup

| Property | Value |
|----------|-------|
| **Name** | `CachedASC` |
| **Type** | MyraAbilitySystemComponent Reference |
| **Replication** | None (client has its own reference) |
| **Initialization** | BeginPlay |

> **Best Practice**: Cache once in BeginPlay, reuse throughout the Character's lifetime.

---

## Step 3: Handle Player Restarts

When a player respawns (e.g., after death), the Character is destroyed and recreated, but the PlayerState persists.

### On Possess or Restart

```
Event PossessedBy (Controller)
  └── Delay (0.1s, wait for PlayerState to be valid)
  └── Get Player State
  └── Cast to BP_MyraPlayerState
  └── Update CachedASC
```

### Alternative: OnRep_PlayerState

```
Event OnRep_PlayerState
  └── Get Player State
  └── Cast to BP_MyraPlayerState
  └── Update CachedASC
```

> **Important**: The Character may exist before the PlayerState is replicated. Always verify the reference is valid before using it.

---

## Step 4: Calling ASC Functions from Character

### Activating an Ability Manually

```
(Character event triggers ability)
  └── Get CachedASC
  └── Try Activate Ability (by tag or class)
        └── Ability Tag: Myra.Ability.Special
```

### Reading Attributes

```
(Get health for local logic)
  └── Get CachedASC
  └── Get Numeric Attribute: Health
  └── Use value (e.g., play low-health sound)
```

### Applying Effects

```
(Character picks up health potion)
  └── Get CachedASC
  └── Make Spec Handle: GE_PotionHeal
  └── Apply Spec to Self (via CachedASC)
```

---

## Step 5: Event-Driven Updates

Instead of polling attributes every frame, listen for changes.

### Attribute Change Delegate

Myra provides callbacks when attributes change:

```
Event BeginPlay
  └── Get CachedASC
  └── Bind to Attribute Change Event
        └── Attribute: Health
        └── Callback: OnHealthChanged
```

### OnHealthChanged Event

```
OnHealthChanged (NewValue)
  └── Update health bar (if UI is on Character)
  └── Play effects (damage flash, low-health warning)
  └── Trigger events (health thresholds)
```

> **Best Practice**: Use event-driven updates instead of polling for better performance.

---

## Step 6: Server vs Client Considerations

### What Runs Where

| Action | Where to Execute |
|--------|------------------|
| Grant abilities | **Server only** |
| Apply effects | **Server** (replicates to client) |
| Read attributes | **Both** (client has replicated values) |
| Activate abilities (input) | **Client** → **Server** |
| UI updates | **Client** |

### Checking Authority

```
Is Locally Controlled?
  ├─ Yes → Player is on this machine
  └─ No → Remote player (don't process input/UI)
```

```
Is Server?
  ├─ Yes → Apply server-only logic
  └─ No → Client-only logic
```

---

## Common Linking Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Accessing ASC in constructor | PlayerState doesn't exist yet | Move to BeginPlay or later |
| Not handling restarts | Cached reference becomes stale | Re-cache on Possess/OnRep |
| Casting to wrong class | PlayerState not recognized | Use correct PlayerState class |
| Client granting abilities | Abilities don't replicate to server | Grant on server only |
| Polling every frame | Performance issues | Use attribute change callbacks |

---

## Complete Example: Character Setup

### Character BeginPlay

```
Event BeginPlay
  └── (Parent class setup)
  └── Wait for PlayerState
        └── Is Valid(PlayerState)?
              ├─ Yes → CacheASC
              └─ No → Delay 0.1s → Retry
  └── Bind to attribute changes
        └── Health → OnHealthChanged
        └── Mana → OnManaChanged
  └── (Other initialization)
```

### CacheASC Function

```
CacheASC (Custom Function)
  └── Get PlayerState
  └── Cast to BP_MyraPlayerState
  └── Get MyraAbilitySystemComponent
  └── Set CachedASC variable
  └── Validate: Is Valid(CachedASC)?
        ├─ Yes → Print "ASC cached successfully"
        └─ No → Print "Failed to cache ASC"
```

### OnHealthChanged Function

```
OnHealthChanged (NewHealth)
  └── (Update character-local effects)
  └── Branch: NewHealth < 25% of MaxHealth?
        ├─ Yes → Play low-health warning sound
        └─ No → Stop warning sound
  └── (Update UI if Character owns HUD)
```

---

## Best Practices

✅ **Do**:
- Cache the ASC reference once in BeginPlay
- Handle player restarts and pawn swaps
- Use attribute change delegates instead of polling
- Verify references are valid before using
- Check server/client authority for operations
- Log errors when ASC access fails

❌ **Don't**:
- Access ASC in the Character constructor
- Assume PlayerState is always valid
- Poll attributes every frame
- Grant abilities from the Character (use PlayerState)
- Forget to update cached reference on restart
- Mix server and client logic without checks

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| CachedASC is null | PlayerState not ready | Delay or retry logic |
| Attributes show 0 | ASC not initialized | Wait for server initialization |
| UI not updating | Not listening to changes | Bind to attribute change events |
| Abilities won't activate | Wrong ASC reference | Verify cast to PlayerState |
| Client-server desync | Applying effects on client | Apply on server only |

---

## Next Steps

- 📊 [Reading Attributes and Updating UI](15-Reading-Attributes-Updating-UI)
- 🎭 [Character Data Pawn Extension](13-Character-Data-Pawn-Extension)
- 💀 [Triggering Death Properly](16-Triggering-Death-Properly)
