# Events Reference

Myra exposes several Blueprint-assignable delegates and Blueprint Native Events you can bind to for UI, gameplay logic, and server-side reactions. This page summarises all of them in one place.

---

## ASC-Level Events (UMyraAbilitySystemComponent)

### OnAttributeChanged

```
Type:   FMyraAttributeChangedDelegate (BlueprintAssignable)
Params: FGameplayAttribute Attribute, float OldValue, float NewValue
```

Fires whenever **any attribute** on the ASC changes, including after replication on clients. This is the primary signal for driving UI (health bars, mana bars, stamina displays, etc.).

**When to use:** Always prefer this for client-side UI. It fires post-replication on all machines.

**Example (Blueprint):**
```
BeginPlay
  → GetMyraAbilitySystemComponent
     → Bind to OnAttributeChanged
        → If Attribute == GetHealthAttribute
             → Update HealthBar percent
```

---

### OnGameplayEffectAttributeExecuted

```
Type:   FMyraGEExecutedDelegate (BlueprintAssignable)
Params: const FMyraGEExecutedInfo& Info
```

Fires on the **server** each time a Gameplay Effect executes on any attribute belonging to this ASC. Carries full execution context.

**When to use:** Server-side game logic — detecting what kind of damage was dealt, spawning server-side VFX via multicast RPCs, triggering AI reactions, starting DoT timers.

**Do not use for:** Client-side UI. Use `OnAttributeChanged` instead.

**FMyraGEExecutedInfo fields:**

| Field | Type | Notes |
|---|---|---|
| `Attribute` | `FGameplayAttribute` | Which attribute was targeted |
| `NewValue` | `float` | Value after processing. Meta attributes (Damage, Healing) will be `0` here — use `Magnitude`. |
| `Magnitude` | `float` | Raw magnitude the GE applied. Always meaningful. |
| `Instigator` | `AActor*` | Actor whose ASC sourced the effect |
| `EffectCauser` | `AActor*` | Physical causer (projectile, melee weapon). May equal `Instigator`. |
| `EffectTags` | `FGameplayTagContainer` | Asset tags on the Gameplay Effect class |

---

## Character-Level Events (AMyraCharacter)

### OnDeathEvent

```
Type:   FMyraOnDeath (BlueprintAssignable)
Params: AMyraCharacter* DeadCharacter, AActor* Killer
```

Fires on the server and owning client when Health reaches zero and the `Myra.GameEvent.Death` event is processed.

**When to use:** Triggering game-wide reactions — updating scoreboards, ending a match, spawning a death marker, etc.

---

### OnHealthChanged

```
Type:   FMyraOnHealthChanged (BlueprintAssignable)
Params: AMyraCharacter* Character, float OldValue, float NewValue
```

Fires on any Health change (damage or healing). Internally routed from `OnAttributeChanged` filtered to the Health attribute.

**When to use:** Character-specific UI (a health bar widget owned by the Character Blueprint).

---

### OnGameplayEffectExecuted (BlueprintNativeEvent)

```cpp
UFUNCTION(BlueprintNativeEvent)
void OnGameplayEffectExecuted(const FMyraGEExecutedInfo& Info);
```

Called on the **server** each time any GE executes on this character's ASC. Override the event in your Character Blueprint.

**Common patterns:**

- Check `Info.EffectTags` for a `Damage.Fire` tag → start a burn animation.
- Check `Info.Attribute == GetHealthAttribute()` → show a damage number via a client RPC.
- Check `Info.Instigator` → notify an AI behaviour tree who attacked this character.

---

### OnDeath (BlueprintNativeEvent)

```cpp
UFUNCTION(BlueprintNativeEvent)
void OnDeath(AActor* Killer);
```

Called when Health reaches zero, after `OnDeathEvent`. Override in your Character Blueprint to:

- Play a death animation montage.
- Enable ragdoll physics.
- Disable collision.
- Delay destruction.

---

## Pawn Extension Component Events

### OnPawnReadyToInitialize

```
Type:   FMyraOnPawnReadyToInitialize (BlueprintAssignable, no params)
```

Fires once PawnData has been applied and the pawn is fully ready for gameplay. Useful if you need to run code that depends on abilities or attribute sets being in place.

---

## Choosing the Right Event

| Goal | Use |
|---|---|
| Update a health bar widget | `OnHealthChanged` or `OnAttributeChanged` (filtered) |
| Detect any attribute change for UI | `OnAttributeChanged` on the ASC |
| Detect damage type server-side | `OnGameplayEffectExecuted` (character event) or `OnGameplayEffectAttributeExecuted` (ASC event) |
| Trigger death FX / game logic | `OnDeathEvent` or `OnDeath` override |
| Know when pawn is ready | `OnPawnReadyToInitialize` |
