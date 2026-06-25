# Events Reference

Myra exposes several Blueprint-assignable delegates and native callbacks. This page lists all of them, when they fire, and what data they carry.

---

## `UMyraAbilitySystemComponent` Delegates

### `OnAttributeChanged`

```
FMyraAttributeChangedDelegate
Signature: (FGameplayAttribute Attribute, float OldValue, float NewValue)
```

Fires whenever **any** attribute on this ASC changes. This fires after replication on clients, making it the correct signal for UI elements like health bars and mana bars.

**When to use:** HUD health/mana bar updates, ability cost display, any client-side attribute feedback.

```cpp
// C++
ASC->OnAttributeChanged.AddDynamic(this, &UMyWidget::HandleAttributeChanged);

// Blueprint: Bind to "On Attribute Changed" on the ASC reference
```

---

### `OnGameplayEffectAttributeExecuted`

```
FMyraGEExecutedDelegate
Signature: (const FMyraGEExecutedInfo& Info)
```

Fires on the **server only** each time a Gameplay Effect executes on an attribute. Carries the full execution context.

**When to use:** Server-side damage logging, kill feed, combo counters, server-authoritative stat tracking.

> Do not use this for client UI updates — bind `OnAttributeChanged` instead, which fires after replication.

#### `FMyraGEExecutedInfo` Fields

| Field | Type | Description |
| --- | --- | --- |
| `Attribute` | `FGameplayAttribute` | The attribute the GE targeted (e.g. `Damage`, `Health`). |
| `NewValue` | `float` | Value of the attribute **after** full processing. For meta attributes (Damage, Healing) this will be `0` because they are zeroed out after conversion. |
| `Magnitude` | `float` | The raw magnitude the GE applied. Always meaningful regardless of meta-attribute zeroing. |
| `Instigator` | `AActor*` | The actor whose ASC sourced this effect (e.g. the attacking player). |
| `EffectCauser` | `AActor*` | The physical actor that caused the hit (e.g. a projectile). May equal `Instigator`. |
| `EffectTags` | `FGameplayTagContainer` | Asset tags defined on the GE class. Use to identify effect types (`Myra.Effect.Damage`, `Myra.Effect.Heal`, etc.) without hard-coding attribute names. |

---

## `AMyraCharacter` / `AMyraPawn` Delegates & Events

### `OnHealthChanged`

```
FMyraOnPawnHealthChanged
Signature: (APawn* Pawn, float OldValue, float NewValue)
```

Broadcast by `UMyraPawnAbilityComponent::HandleHealthChanged()` whenever the Health attribute changes on the resolved ASC. Fires on the server and (after replication) on owning clients.

---

### `OnDeath` (BlueprintNativeEvent)

```cpp
void OnDeath(APawn* DeadPawn);
```

Called by `UMyraPawnAbilityComponent::HandleDeathTag()` when the `Myra.State.Dead` tag is applied. Override this in Blueprint to play death animations, show death screens, trigger ragdoll, etc.

Default implementation:
- `AMyraCharacter::OnDeath_Implementation` — disables capsule collision, stops and disables movement.
- `AMyraPawn::OnDeath_Implementation` — disables root component collision, stops and deactivates the movement component.

---

### `OnGameplayEffectExecuted` (BlueprintNativeEvent)

```cpp
void OnGameplayEffectExecuted(const FMyraGEExecutedInfo& Info);
```

Forwarded from `UMyraPawnAbilityComponent::HandleGameplayEffectExecuted()`, which itself is bound to the ASC's `OnGameplayEffectAttributeExecuted` delegate. Fires **server-only**.

Override in Blueprint to react to specific GE executions (e.g. play a hit react animation when damage is applied).

---

### `ModifyDamageBeforeApplication` (BlueprintNativeEvent)

```cpp
bool ModifyDamageBeforeApplication(float InDamage, float& OutDamage);
```

Called by `UMyraPawnAbilityComponent::ModifyDamageBeforeApplication()`, which is itself called by `UMyraAbilitySystemComponent::ModifyDamageBeforeApplication_Implementation()`.

Override in Blueprint on the character/pawn to intercept damage before it reaches Health (e.g. for a Shield system). Return `true` if you handled the damage; `false` to allow the default passthrough.

---

## `AMyraPlayerState` Events

### `ModifyDamageBeforeApplication` (BlueprintNativeEvent)

Same signature and purpose as the pawn version, but on the PlayerState. The ASC checks the pawn avatar first; the PlayerState version serves as a fallback. Return `true` only if you fully handled the damage.

---

## `IMyraPawnAvatarInterface` (Internal Callbacks)

These are implemented by `AMyraCharacter` and `AMyraPawn` and called internally by `UMyraPawnAbilityComponent`. You rarely need to call these directly but may want to override them in C++ subclasses.

| Method | Called when |
| --- | --- |
| `HandleMyraAbilitySystemInitialized()` | ASC is fully initialised and attribute callbacks are bound. |
| `HandleMyraAbilitySystemUninitialized()` | ASC is reset (e.g. on `EndPlay` or unpossess). |
| `HandleMyraHealthChanged(OldValue, NewValue)` | Health attribute changes. Broadcasts `OnHealthChanged`. |
| `ModifyMyraDamageBeforeApplication(InDamage, OutDamage)` | Damage pipeline hook (delegates to the pawn's `ModifyDamageBeforeApplication` BNE). |
| `HandleMyraDeath(DeadPawn)` | `Myra.State.Dead` tag is applied. Calls `OnDeath`. |
| `HandleMyraGameplayEffectExecuted(Info)` | A GE executed on an attribute. Calls `OnGameplayEffectExecuted`. |

---

## Native Gameplay Tags Sent as Events

| Tag | Sent from | Purpose |
| --- | --- | --- |
| `Myra.GameEvent.Death` | `UMyraDefaultAttributeSet::PostGameplayEffectExecute` | Health reached 0. Bind ability trigger to this for death-reaction abilities. |
| `Myra.GameEvent.FullHeal` | Declared but not yet fired automatically. Reserved for future use. | Healing restored Health to MaxHealth. |

See [12-Gameplay Tags Reference](https://github.com/archangel4031/Myra/wiki/12-Gameplay-Tags-Reference) for the full tag list.
