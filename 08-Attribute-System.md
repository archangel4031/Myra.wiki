# Attribute System

Myra's attribute system is built on three layers:

1. **`UMyraBaseAttributeSet`** — abstract base that routes `PostAttributeChange` and `PostGameplayEffectExecute` events up to the ASC's Blueprint-visible delegates.
2. **`UMyraDefaultAttributeSet`** — the built-in Health set, always present on every Myra ASC.
3. **Generated sets** — custom attribute sets produced by the [Attribute Set Generator](https://github.com/archangel4031/Myra/wiki/09-Attribute-Set-Generator).

---

## `UMyraDefaultAttributeSet`

Automatically created and registered with the ASC in `UMyraAbilitySystemComponent::EnsureDefaultAttributeSet()`, which is called from `InitAbilityActorInfo`.

| Attribute | Type | Replicates | Description |
| --- | --- | --- | --- |
| `Health` | `FGameplayAttributeData` | Yes | Current health. Clamped to `[0, MaxHealth]`. |
| `MaxHealth` | `FGameplayAttributeData` | Yes | Maximum health. Clamped to `>= 1`. |
| `Damage` | `FGameplayAttributeData` | No | Meta attribute (transient). Applied GEs write to this; `PostGameplayEffectExecute` converts it to Health reduction and zeroes it out. |
| `Healing` | `FGameplayAttributeData` | No | Meta attribute (transient). Applied GEs write to this; `PostGameplayEffectExecute` converts it to Health increase and zeroes it out. |

---

## Damage & Healing Pipeline

Apply damage by creating a Gameplay Effect that modifies the **Damage** attribute (Add modifier). Apply healing via the **Healing** attribute. `UMyraDefaultAttributeSet::PostGameplayEffectExecute()` handles the rest:

```
GE applies to Damage attribute
  └─► PostGameplayEffectExecute fires
        ├─► Read LocalDamage = GetDamage()
        ├─► SetDamage(0)          ← zero out meta attribute
        ├─► ModifyDamageBeforeApplication(LocalDamage)  ← optional shield routing
        ├─► SetHealth(Health - FinalDamage)
        └─► If Health <= 0:
              ├─► SendGameplayEventToActor(Myra.GameEvent.Death)
              └─► ASC->AddLooseGameplayTag(Myra.State.Dead)
                    └─► tag count clamped to 1 to prevent repeated death triggers
```

### Custom Damage Routing (Shield)

Override `ModifyDamageBeforeApplication` in a **Blueprint subclass of `UMyraAbilitySystemComponent`** to absorb damage into a secondary attribute (e.g. Shield) before it reaches Health:

1. Read `ShieldAttribute` value.
2. Calculate absorbed = min(Shield, InDamage).
3. Reduce Shield by that amount (via `SetAttributeValue` or a GE).
4. Return `InDamage - absorbed` so only the remainder reaches Health.

---

## Death & Respawn

### Death (automatic)

When `Health <= 0` after `PostGameplayEffectExecute`:

1. `Myra.GameEvent.Death` is sent via `SendGameplayEventToActor` — bind gameplay abilities with this as a trigger tag if you need reaction abilities (ragdoll, death animation).
2. `Myra.State.Dead` is added as a loose tag to the ASC (count clamped to 1).
3. `UMyraPawnAbilityComponent::HandleDeathTag()` fires → calls `IMyraPawnAvatarInterface::HandleMyraDeath()` → `OnDeath` (Blueprint overrideable on both `AMyraCharacter` and `AMyraPawn`).

The default `OnDeath` implementation disables collision and stops movement.

### Respawn

Call `UMyraPawnAbilityComponent::Respawn()` from the server:

```cpp
// C++
PawnAbilityComponent->Respawn();

// Blueprint: "Respawn" node on the Pawn Ability Component reference
```

This removes `Myra.State.Dead` and applies the component's `RespawnGameplayEffect`. Assign a GE that uses **Override** modifiers to restore Health (and any other attributes) to their maximum values.

---

## `UMyraBaseAttributeSet`

Every attribute set in Myra (including generated ones) inherits from `UMyraBaseAttributeSet` instead of `UAttributeSet` directly. This base class overrides two virtuals:

- **`PostAttributeChange`** → calls `UMyraAbilitySystemComponent::NotifyAttributeChanged()` → broadcasts `OnAttributeChanged` to Blueprint.
- **`PostGameplayEffectExecute`** → calls `UMyraAbilitySystemComponent::NotifyGameplayEffectExecuted()` → broadcasts `OnGameplayEffectAttributeExecuted` to Blueprint (server-only).

This means any custom attribute set inheriting from `UMyraBaseAttributeSet` automatically participates in Myra's event system — you don't need to wire anything up manually.

---

## Adding Custom Attributes

The recommended workflow:

1. **Create a `UMyraAttributeDefinition` asset** in the Content Browser (right-click → Myra → Attribute Definition).
2. Name your attribute set (e.g. "Mana") and add attribute entries.
3. **Run the Attribute Set Wizard** (Tools → Myra → Attribute Set Wizard).
4. Select your definition asset and click **Generate Attribute Set**.
5. Close the editor, run `CleanUEBuild.ps1`, regenerate VS project files, and rebuild.
6. Add the generated class to a `UMyraAbilitySet`'s **Granted Attribute Sets** array.

See [09-Attribute Set Generator](https://github.com/archangel4031/Myra/wiki/09-Attribute-Set-Generator) for full details.

---

## Attribute Initialisation

Use exactly **one** initialisation path per pawn to avoid duplicate-application warnings:

| Path | When to use |
| --- | --- |
| `FMyraAbilitySet_GameplayEffect` with `bTreatAsAttributeInitializationEffect = true` | When all attributes and their init GE are bundled together in one `UMyraAbilitySet` |
| `UMyraPawnData.DefaultAttributeInitEffect` | When the init GE is per-pawn-type and lives in PawnData |
| `UMyraPawnAbilityComponent.DefaultAttributeInitEffect` | When the init GE is per-character instance (single-player / AI) |

All three paths use `ApplyInitializationEffectOnce()` internally, which de-duplicates applications of the same GE class and logs a warning if you accidentally apply it twice.
