# Myra Player State

`AMyraPlayerState` hosts the `UMyraAbilitySystemComponent` for **multiplayer games**. Because the PlayerState persists across character deaths and respawns, cooldowns, stacks, and active Gameplay Effects are preserved when the player's pawn is destroyed and recreated.

---

## When to Use

Use `AMyraPlayerState` (and keep `bUsePlayerStateASC = true` on your character) whenever:

- You have a multiplayer game where characters can die and respawn.
- You want ability cooldowns to survive respawning.
- You want to track player state independently of which pawn they control.

For single-player or pure AI characters you do **not** need this — set `bUsePlayerStateASC = false` on your character instead.

---

## Setup

1. Create a Blueprint subclass of `AMyraPlayerState` (or use it directly).
2. In your **Game Mode**, set `PlayerStateClass` to your subclass.
3. Add your `UMyraAbilitySet` data assets to the **Default Ability Sets** array.
4. Make sure your character's `bUsePlayerStateASC = true` (the default).

---

## Configuration Properties

| Property | Type | Description |
|---|---|---|
| `DefaultAbilitySets` | `TArray<UMyraAbilitySet*>` | Ability sets granted automatically when this PlayerState initialises. Add your ability sets here to grant abilities, attribute sets, and startup Gameplay Effects all at once. |

---

## Typed Accessors (Blueprint-callable)

| Function | Returns |
|---|---|
| `GetMyraAbilitySystemComponent()` | `UMyraAbilitySystemComponent*` — typed ASC, faster than casting |
| `GetBaseAttributeSet()` | `UMyraDefaultAttributeSet*` — built-in Health attribute set |
| `GetHealth()` | `float` |
| `GetMaxHealth()` | `float` |
| `GetHealthPercent()` | `float` — Health / MaxHealth, clamped 0–1 |

---

## Components

| Component | Type | Description |
|---|---|---|
| `AbilitySystemComponent` | `UMyraAbilitySystemComponent` | The ASC. Lives here so it survives respawns. |
| `AttributeSet` | `UMyraDefaultAttributeSet` | Built-in Health attribute set, constructed automatically. Add project-specific sets through `UMyraAbilitySet`. |

---

## Override Points

| Virtual Function | When to Override |
|---|---|
| `OnAbilityActorInfoSet()` | Called once the ASC avatar is assigned (after possession or after PlayerState replication on clients). Use this for post-init work. |
| `ModifyDamageBeforeApplication(float Damage, const FGameplayTagContainer& DamageTags)` | Override to implement custom damage logic (e.g., reduce shield attribute before health). Return the modified damage amount. |
