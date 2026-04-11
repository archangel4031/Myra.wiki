# 16 - How to Trigger Death Properly in the Current Plugin

This page covers how to handle character death correctly using the Myra plugin's GAS architecture.

---

## How Death Works in GAS

### The Death Pipeline

```
Character takes damage
  └── Health attribute decreases
  └── Health reaches 0 (or below)
  └── Death detected (via attribute check or tag)
  └── Death tag applied (Myra.Status.Dead)
  └── Active abilities canceled
  └── Input disabled
  └── Death effects triggered (animation, sound, ragdoll)
  └── Character removed or respawned
```

---

## Step 1: Detect Death

### Method 1: Health Attribute Check

Listen for Health attribute changes:

```
(Bind to Health attribute change)
  └── OnHealthChanged (NewValue)
        └── Branch: NewValue <= 0?
              ├─ Yes → TriggerDeath
              └─ No → (Continue normally)
```

### Method 2: Gameplay Tag Detection

Apply a **Death tag** when health reaches 0:

```
(Apply damage that kills character)
  └── Health reaches 0
  └── Apply Gameplay Tag: Myra.Status.Dead
```

Then listen for the tag:

```
(Bind to Gameplay Tag added)
  └── OnTagAdded (Tag)
        └── Branch: Tag == Myra.Status.Dead?
              ├─ Yes → TriggerDeath
              └─ No → (Ignore)
```

> **Recommended**: Use both methods for redundancy.

---

## Step 2: What Happens on Death

### Automatic GAS Behavior

When a character dies, GAS automatically:

- ✅ **Cancels active abilities** (abilities end with `Canceled` status)
- ✅ **Removes infinite effects** (constant buffs expire)
- ✅ **Preserves duration effects** (if configured to do so)

### Manual Death Handling

You need to manually:

- ❌ Play death animation
- ❌ Disable input
- ❌ Trigger ragdoll (optional)
- ❌ Spawn death effects (particles, sound)
- ❌ Remove character or trigger respawn
- ❌ Award experience / loot (for enemies)

---

## Step 3: Implement Death Logic

### TriggerDeath Function

```
TriggerDeath (Custom Function)
  └── Apply Death Tag
        └── Add Gameplay Tag: Myra.Status.Dead
  └── Disable Input
        └── Disable input on Character
  └── Cancel All Abilities
        └── Cancel all active abilities on ASC
  └── Play Death Animation
        └── Montage: M_Death
  └── Trigger Death Effects
        └── Spawn particle effect
        └── Play death sound
  └── (Optional) Enable Ragdoll
        └── Enable physics on mesh
  └── (Optional) Start Respawn Timer
        └── Delay 5.0s → RespawnCharacter
```

### Where to Call TriggerDeath

```
OnHealthChanged (NewValue)
  └── Branch: NewValue <= 0?
        ├─ Yes → TriggerDeath
        └─ No → (Continue)
```

---

## Step 4: Server Authority on Death

### Death Must Be Server-Authoritative

```
(Server only)
  └── Branch: Is Server?
        ├─ Yes → Process death
        │     └── Apply Death tag
        │     └── Cancel abilities
        │     └── Notify clients (via replication)
        └─ No → Ignore (server handles it)
```

### Client-Side Death Feedback

Clients receive replicated updates:

- ✅ Death tag replicates
- ✅ Health value replicates
- ✅ Ability cancellation replicates

Clients can then play **local-only** effects:

```
(On client)
  └── Death tag added (replicated from server)
  └── Play client-only death animation
  └── Show "You Died" screen
  └── Disable local input
```

---

## Step 5: Respawn System

### Basic Respawn

```
TriggerDeath
  └── (Death logic)
  └── Start Respawn Timer
        └── Delay: 5.0 seconds
        └── RespawnCharacter
```

### RespawnCharacter Function

```
RespawnCharacter
  └── Get PlayerStart location
  └── Teleport Character to PlayerStart
  └── Reset Health to MaxHealth
        └── Apply GE_ResetStats
  └── Remove Death Tag
        └── Remove Gameplay Tag: Myra.Status.Dead
  └── Re-enable Input
  └── Play respawn effects
```

### Full Respawn Flow

```
Death Trigger
  └── Apply Death Tag
  └── Cancel Abilities
  └── Play Death Animation
  └── Disable Input
  └── Wait 5 seconds
  └── Teleport to PlayerStart
  └── Reset Stats (GE_ResetStats)
  └── Remove Death Tag
  └── Re-enable Input
  └── Play Respawn Animation
```

---

## Step 6: Death Effects

### Visual Effects

```
TriggerDeath
  └── Spawn Particle at Character Location
        └── Particle: P_DeathExplosion
  └── Play Sound at Location
        └── Sound: SFX_Death
```

### Ragdoll (Optional)

```
TriggerDeath
  └── Enable Physics on Mesh
  └── Set All Bodies Simulate Physics
  └── (Optional) Add impulse velocity
  └── Wait for respawn
  └── Disable Physics (on respawn)
```

---

## Example: Player Death Flow

### Complete Implementation

```
Character Blueprint

Variables:
  └── bIsDead (Boolean)

Event Graph:
  Event BeginPlay
    └── Bind to Health Change → OnHealthChanged
  
  OnHealthChanged (NewValue)
    └── Branch: NewValue <= 0 AND NOT bIsDead?
          ├─ Yes → TriggerDeath
          └─ No → (Ignore)
  
  TriggerDeath
    └── Set bIsDead = true
    └── (Server only) Apply Death Tag
    └── Disable Input
    └── Cancel All Abilities
    └── Play Death Montage: M_Death
    └── Spawn Death Effects
    └── Start Respawn Timer (5s)
          └── RespawnCharacter
  
  RespawnCharacter
    └── Teleport to PlayerStart
    └── Apply GE_ResetStats
    └── Remove Death Tag
    └── Set bIsDead = false
    └── Re-enable Input
    └── Play Respawn Montage
```

---

## Example: Enemy Death flow

### Enemies Don't Respawn (Usually)

```
Enemy Character Blueprint

OnHealthChanged (NewValue)
  └── Branch: NewValue <= 0?
        ├─ Yes → EnemyDeath
        └─ No → (Continue)

EnemyDeath
  └── Apply Death Tag
  └── Cancel Abilities
  └── Play Death Animation
  └── Drop Loot
        └── Spawn loot items
  └── Award Experience
        └── Add XP to player
  └── Destroy Character
        └── Delay 3s → Destroy Actor
```

---

## Common Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Not checking server | Death processed twice | Use `Is Server?` check |
| Abilities persist after death | Not canceling abilities | Call `CancelAllAbilities` |
| Input still works | Not disabling input | Explicitly disable input |
| Death tag not applied | Can't detect death state | Apply `Myra.Status.Dead` |
| Character stuck in death animation | Not resetting state | Reset on respawn |
| Respawn at wrong location | Not using PlayerStart | Teleport to valid PlayerStart |
| Stats not reset | Not applying reset effect | Use `GE_ResetStats` |

---

## Debugging Death

### Verify Death Tag

```
(Get ASC)
  └── Has Gameplay Tag: Myra.Status.Dead?
        ├─ Yes → Character is dead
        └─ No → Character is alive
```

### Check Cancelled Abilities

```
(On ability canceled)
  └── Print String: "Ability canceled due to death"
```

### Death Logging

```
TriggerDeath
  └── Print String: "Character died. Starting death sequence."
  └── Log each step for debugging
```

---

## Best Practices

✅ **Do**:
- Apply a Death tag for consistent state tracking
- Cancel all active abilities on death
- Disable input immediately
- Handle death on the server
- Replicate death state to clients
- Reset character state on respawn
- Provide visual/audio feedback for death
- Test death in multiplayer thoroughly

❌ **Don't**:
- Let abilities continue after death
- Process death on the client only
- Forget to reset stats on respawn
- Leave input enabled during death
- Hardcode death logic in multiple places
- Ignore edge cases (damage over time killing after death)
- Skip death tag application

---

## Next Steps

- 🛠️ [Troubleshooting](17-Troubleshooting)
- 📋 [Suggested Beginner Workflow](18-Suggested-Beginner-Workflow)
- 💡 [Final Advice](19-Final-Advice)
