# Pawn Data & Pawn Extension Component

> **Note (beta-4+):** GAS initialization — granting ability sets, init effects, and attribute callbacks — is now handled exclusively by **`UMyraPawnAbilityComponent`**. `UMyraPawnExtensionComponent` is now responsible only for **PawnData-driven ability grants** (server-side, from the PawnData asset) and **Enhanced Input binding** (adding mapping contexts, binding ability input actions to the ASC).
>
> See [03c-Pawn-Ability-Component](03c-Pawn-Ability-Component) for full GAS lifecycle documentation.

---

## UMyraPawnData

`UMyraPawnData` is a `UPrimaryDataAsset` that stores the configuration for a specific pawn type. Assign it to `UMyraPawnExtensionComponent::PawnData` in your pawn Blueprint's Details panel.

### Properties

| Property | Type | Description |
|---|---|---|
| `AbilitySets` | `TArray<UMyraAbilitySet*>` | Ability sets granted by `UMyraPawnExtensionComponent` when the pawn becomes ready (server only). |
| `DefaultAttributeInitEffect` | `TSubclassOf<UGameplayEffect>` | GE applied once via `ApplyInitializationEffectOnce` to set starting attribute values. Use only one initialization path per pawn. |
| `InputConfig` | `UMyraInputConfig*` | Input config mapping Enhanced Input actions to gameplay tags for ability binding. |
| `DefaultInputMappings` | `TArray<FMyraInputMappingContext>` | Input Mapping Contexts added to the local player's Enhanced Input subsystem when the pawn is locally controlled. |

---

## UMyraPawnExtensionComponent

`UMyraPawnExtensionComponent` is a lightweight actor component. Its two jobs are:

1. **Applying PawnData** — on the server, once the ASC avatar is ready, grants the ability sets defined in `PawnData` and applies `PawnData->DefaultAttributeInitEffect`.
2. **Binding Enhanced Input** — on the locally-controlled client, adds mapping contexts and binds ability input actions to the ASC via `UMyraInputComponent::BindAbilityActions`.

### Static Finder

```cpp
UMyraPawnExtensionComponent* Ext =
    UMyraPawnExtensionComponent::FindPawnExtensionComponent(SomeActor);
```

### Lifecycle Callbacks

`AMyraCharacter` and `AMyraPawn` call these automatically. The component should not be called directly in most cases.

| Method | Triggered by |
|---|---|
| `HandlePlayerStateReplicated()` | `UMyraPawnAbilityComponent` after PlayerState ASC resolves |
| `HandleAvatarSet()` | `UMyraPawnAbilityComponent` after `InitAbilityActorInfo` completes |
| `HandleControllerChanged()` | Pawn's `SetupPlayerInputComponent` |
| `HandlePawnUninitialized()` | Pawn unpossession / EndPlay |
| `SetupPlayerInputComponent(InputComponent)` | Pawn's `SetupPlayerInputComponent` |

### OnPawnReadyToInitialize

```cpp
UPROPERTY(BlueprintAssignable)
FMyraOnPawnReadyToInitialize OnPawnReadyToInitialize;
```

Broadcast once when both the ASC avatar is set and PawnData has been applied. Bind to this in Blueprint if you need a reliable "GAS is ready" signal from the pawn itself rather than from `UMyraPawnAbilityComponent::HandleMyraAbilitySystemInitialized`.

---

## Typical PawnData Setup

1. Right-click in the Content Browser → **Myra → Pawn Data** to create a new asset.
2. Add one or more **Ability Sets** referencing your `UMyraAbilitySet` assets.
3. Optionally set **Default Attribute Init Effect** (leave blank if the AbilitySet already includes an init effect marked `bTreatAsAttributeInitializationEffect = true`).
4. Set **Input Config** to your `UMyraInputConfig` asset.
5. Add one or more **Default Input Mappings** (your `UInputMappingContext` assets with priorities).
6. Assign the PawnData asset to `PawnExtensionComponent->PawnData` in your Character or Pawn Blueprint.

---

## Attribute Initialization — One Path Only

Myra guards against applying the same attribute init GE twice via `ApplyInitializationEffectOnce`. Even so, choose only **one** of the following paths per pawn to avoid confusion:

| Path | Where to set it |
|---|---|
| Via AbilitySet | Mark `bTreatAsAttributeInitializationEffect = true` on the GE entry inside `UMyraAbilitySet` |
| Via PawnData | Set `UMyraPawnData::DefaultAttributeInitEffect` |
| Via PawnAbilityComponent | Set `UMyraPawnAbilityComponent::DefaultAttributeInitEffect` |
| Via PlayerState AbilitySet | Add a marked GE entry to an AbilitySet in `AMyraPlayerState::DefaultAbilitySets` |