# Myra Character

`AMyraCharacter` is the base character class for Myra. It implements `IAbilitySystemInterface` and `IGameplayTagAssetInterface`, and supports both multiplayer (ASC on PlayerState) and single-player/AI (ASC on Character) modes via a single toggle.

---

## Setup

1. Create a Blueprint subclass of `AMyraCharacter`.
2. Choose your ASC location (see below).
3. Your character comes with a `UMyraPawnExtensionComponent` attached by default — assign your `UMyraPawnData` asset to it.

---

## ASC Location Toggle

| Property | Type | Default | Description |
|---|---|---|---|
| `bUsePlayerStateASC` | `bool` | `true` | When `true`, the character uses the ASC from `AMyraPlayerState`. Set `false` for single-player or AI. |

### Multiplayer (bUsePlayerStateASC = true)

- The ASC lives on `AMyraPlayerState` and persists across respawns.
- The Character caches a pointer to that ASC after possession.
- Your Game Mode must use `AMyraPlayerState` (or a subclass) as its `PlayerStateClass`.

### Single-Player / AI (bUsePlayerStateASC = false)

- The ASC is created and owned by the Character itself.
- `DefaultAbilitySets` on the character are granted during `BeginPlay`.
- No `AMyraPlayerState` is required.

> If `bUsePlayerStateASC` is `true` but no compatible `AMyraPlayerState` is found at runtime, Myra automatically falls back to using the character-owned ASC.

---

## Configuration Properties

| Property | Type | Condition | Description |
|---|---|---|---|
| `DefaultAbilitySets` | `TArray<UMyraAbilitySet*>` | `!bUsePlayerStateASC` | Ability sets granted when the character owns the ASC. |
| `DefaultAttributeInitEffect` | `TSubclassOf<UGameplayEffect>` | Always | Instant GE that sets initial attribute values. Use only **one** init path per character (this, PawnData, or an AbilitySet init entry). |

---

## Attribute Helpers (Blueprint-callable)

| Function | Returns | Notes |
|---|---|---|
| `GetHealth()` | `float` | Current Health value |
| `GetMaxHealth()` | `float` | Current MaxHealth value |
| `GetHealthPercent()` | `float` | `Health / MaxHealth`, clamped 0–1. Use for health bar widgets. |

---

## State Queries

| Function | Returns |
|---|---|
| `IsAlive()` | `bool` — `true` if `Health > 0` |
| `IsDead()` | `bool` — shorthand for `!IsAlive()` |

---

## Typed ASC Accessors

| Function | Returns |
|---|---|
| `GetAbilitySystemComponent()` | `UAbilitySystemComponent*` — standard interface getter |
| `GetMyraAbilitySystemComponent()` | `UMyraAbilitySystemComponent*` — typed, Myra-specific |
| `GetBaseAttributeSet()` | `const UMyraDefaultAttributeSet*` |

---

## Events

| Delegate | Parameters | When |
|---|---|---|
| `OnDeathEvent` | `AMyraCharacter* DeadCharacter, AActor* Killer` | When Health reaches 0. Fires on server and owning client. |
| `OnHealthChanged` | `AMyraCharacter* Character, float OldValue, float NewValue` | On any Health change. |

### OnGameplayEffectExecuted (BlueprintNativeEvent)

```cpp
UFUNCTION(BlueprintNativeEvent, Category = "Myra|Events")
void OnGameplayEffectExecuted(const FMyraGEExecutedInfo& Info);
```

Override this in your Character Blueprint to react to any Gameplay Effect execution on this character's ASC. Use `Info.Attribute` to know which attribute was affected, `Info.EffectTags` to identify the effect type, and `Info.Instigator` to know who caused it.

> **Note:** This fires **server-side only**. For client-side UI, bind to `OnHealthChanged` or the ASC's `OnAttributeChanged` delegate instead.

### OnDeath (BlueprintNativeEvent)

```cpp
UFUNCTION(BlueprintNativeEvent, Category = "Myra|Events")
void OnDeath(AActor* Killer);
```

Override in Blueprints to play death animations, trigger ragdoll physics, disable collision, etc.

---

## Components

| Component | Type | Description |
|---|---|---|
| `PawnExtensionComponent` | `UMyraPawnExtensionComponent` | Handles PawnData application and Enhanced Input ability binding. Always present. |
| `OwnedAbilitySystemComponent` | `UMyraAbilitySystemComponent` | The character-owned ASC. Created even in PlayerState mode but only used as the active ASC when `bUsePlayerStateASC` is `false`. |

---

## Override Points

| Virtual Function | When to Override |
|---|---|
| `OnAbilitySystemInitialized()` | Called once the ASC avatar is fully set up on both server and client. Good place to bind to attribute change delegates. |
| `ModifyDamageBeforeApplication(float Damage, const FGameplayTagContainer& DamageTags)` | Override to implement custom damage logic (e.g., reduce shield attribute before health). Return the modified damage amount. |
| `OnDeath_Implementation()` | Handle death visuals, disable input, etc. |
| `OnGameplayEffectExecuted_Implementation()` | React to GE execution server-side. |
