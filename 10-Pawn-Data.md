# Pawn Data & Pawn Extension Component

Myra separates **what a pawn can do** (its abilities, attributes, and input bindings) from **the pawn class itself**. This separation is handled by two classes: `UMyraPawnData` and `UMyraPawnExtensionComponent`.

---

## UMyraPawnData

`UMyraPawnData` is a **Primary Data Asset** that describes the GAS and input configuration for any pawn — a player character, an AI unit, a vehicle, or a turret. Because it is a data asset, you can swap pawn configurations without touching C++ or Blueprints.

### Creating a Pawn Data Asset

1. In the Content Browser, right-click → **Myra → Pawn Data**.
2. Name the asset (e.g. `DA_PawnData_Player`, `DA_PawnData_EnemyWarrior`).
3. Fill in the properties below.

### Properties

| Property | Type | Description |
|---|---|---|
| `AbilitySets` | `TArray<UMyraAbilitySet*>` | Ability sets granted to this pawn when Myra initialises it. These are applied via the Pawn Extension Component once the ASC avatar is ready. |
| `DefaultAttributeInitEffect` | `TSubclassOf<UGameplayEffect>` | Instant GE that sets starting attribute values. Use only **one** init path per pawn. |
| `InputConfig` | `UMyraInputConfig*` | Describes native and ability input action-to-tag mappings for this pawn. |
| `DefaultInputMappings` | `TArray<FMyraInputMappingContext>` | Enhanced Input Mapping Contexts to add for the owning local player when this pawn becomes active. Each entry has a `MappingContext` and a `Priority`. |

---

## UMyraPawnExtensionComponent

A lightweight `UActorComponent` that lives on `AMyraCharacter`. It is responsible for:

- Applying `PawnData` (granting ability sets, applying the init GE) once the ASC avatar is ready.
- Binding Enhanced Input ability actions automatically once the local input component is available.
- Cleanly removing pawn-scoped grants when the pawn is un-possessed or destroyed.

### Adding to a Character

`AMyraCharacter` already creates and attaches a `UMyraPawnExtensionComponent` by default — you do not need to add it manually. Just set the `PawnData` property on the component in your Character Blueprint's Details panel.

You can manually add it to any other pawn class that extends `AMyraCharacter`. For example, you could add it to a custom AI unit class, a vehicle, or a turret.

### Configuration

| Property | Type | Description |
|---|---|---|
| `PawnData` | `UMyraPawnData*` | The pawn configuration asset to use. Assign your `DA_PawnData_*` asset here. |

### Key Methods (Blueprint-callable)

These are called internally by `AMyraCharacter` in the correct lifecycle order. You only need to call them directly if you are implementing a custom pawn class that does not extend `AMyraCharacter`.

| Method | When to call |
|---|---|
| `HandlePlayerStateReplicated()` | When PlayerState replication is confirmed on PlayerState-ASC pawns. |
| `HandleAvatarSet()` | After `InitAbilityActorInfo` assigns the pawn avatar on the ASC. |
| `HandleControllerChanged()` | When controller ownership changes on a locally controlled pawn. |
| `HandlePawnUninitialized()` | When the pawn is un-possessed — removes pawn-scoped grants and input state. |
| `SetupPlayerInputComponent(UInputComponent*)` | From `SetupPlayerInputComponent` — auto-binds ability input. |

### Static Helper

```cpp
static UMyraPawnExtensionComponent* FindPawnExtensionComponent(const AActor* Actor);
```

A `BlueprintCallable` / `BlueprintPure` static that finds the component on any actor. Returns `null` if the actor doesn't have one.

### Events

| Delegate | When |
|---|---|
| `OnPawnReadyToInitialize` | Fires once PawnData has been applied and the pawn is fully ready. |

### State Query

```cpp
bool IsReadyToInitialize() const;
```

Returns `true` once PawnData has been applied and the pawn is ready for gameplay.

---

## Lifecycle — How PawnData is Applied

```
AMyraCharacter::PossessedBy (Server)
  └─► InitAbilityActorInfo (ASC avatar set)
        └─► PawnExtensionComponent::HandleAvatarSet()
              └─► CheckPawnReadyToInitialize()
                    └─► ApplyPawnData()
                          ├─► GrantAbilitySet() for each AbilitySet in PawnData
                          ├─► ApplyInitializationEffectOnce() if DefaultAttributeInitEffect is set
                          └─► OnPawnReadyToInitialize.Broadcast()

AMyraCharacter::SetupPlayerInputComponent (Local Client)
  └─► PawnExtensionComponent::SetupPlayerInputComponent()
        └─► TryInitializePlayerInput()
              └─► BindAbilityActions() for each AbilityInputAction in InputConfig
```

When the pawn is un-possessed (`HandlePawnUninitialized`), all pawn-scoped ability set grants, active effects, attribute sets, and input bindings are removed cleanly, allowing re-initialization on re-possession.
