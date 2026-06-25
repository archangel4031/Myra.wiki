# Input System

Myra connects Enhanced Input actions to GAS ability activation through **input tags** — `FGameplayTag` values stored in each ability spec's `DynamicSpecSourceTags`. When a button is pressed, Myra finds all specs with a matching tag and activates them.

---

## How It Works

```
InputMappingContext (in UMyraPawnData)
  └─► UMyraInputConfig (maps UInputAction → FGameplayTag)
        └─► UMyraInputComponent::BindAbilityActions()
              └─► UMyraAbilitySystemComponent::AbilityInputTagPressed(Tag)
                    └─► Finds specs whose DynamicSpecSourceTags.HasTagExact(Tag)
                          └─► TryActivateAbility(Handle)
```

The `DynamicSpecSourceTags` field is Myra's input routing contract. Any ability granted without a tag in that field will silently fail to respond to input.

---

## Granting Abilities with Input Binding

### Via `UMyraAbilitySet` (recommended)

Set the `InputTag` field on each `FMyraAbilitySet_GameplayAbility` entry in your `UMyraAbilitySet` data asset. `UMyraAbilitySet::GiveToAbilitySystem()` populates `DynamicSpecSourceTags` automatically.

### Via `GiveAbilityWithInputTag` (C++ / Blueprint)

When granting abilities individually, use `UMyraAbilitySystemComponent::GiveAbilityWithInputTag()` instead of the engine's built-in **Give Ability** node:

```cpp
FGameplayAbilitySpecHandle Handle = ASC->GiveAbilityWithInputTag(
    UMyFireAbility::StaticClass(),
    /*Level=*/ 1,
    FGameplayTag::RequestGameplayTag("Myra.Input.Ability.Slot1"));
```

> **Why not the built-in Give Ability node?** The engine's `UAbilitySystemComponent::GiveAbility()` does not populate `DynamicSpecSourceTags`. Myra has no way to route input to an ability that has no tag in that container.

### Fixing abilities granted via the built-in node

If you already used the engine's node, you can retrofit an input tag using `SetAbilityInputTag`:

```cpp
// SpecHandle comes from the return value of the Give Ability node / GiveAbility()
ASC->SetAbilityInputTag(SpecHandle, FGameplayTag::RequestGameplayTag("Myra.Input.Ability.Slot2"));
```

To remove an input binding without revoking the ability:

```cpp
ASC->ClearAbilityInputTag(SpecHandle);
```

---

## UMyraInputConfig

A `UMyraInputConfig` data asset maps `UInputAction` assets to `FGameplayTag` values. It has two arrays:

| Array | Purpose |
| --- | --- |
| `NativeInputActions` | Actions handled by pawn/controller code (Move, Look, Jump, etc.) |
| `AbilityInputActions` | Actions forwarded to the GAS via `AbilityInputTagPressed` / `AbilityInputTagReleased` |

Reference your `UMyraInputConfig` from a `UMyraPawnData` asset. `UMyraPawnExtensionComponent` will bind all ability actions automatically when the pawn is possessed.

---

## UMyraInputComponent

`UMyraInputComponent` is a thin subclass of `UEnhancedInputComponent` that provides two sets of helpers:

### Static helpers (usable from any input component)

**`BindAbilityActions(InputComponent, InputConfig, ASC, OutBindHandles)`**

Iterates all `AbilityInputActions` in the config and binds:
- `ETriggerEvent::Started` → `AbilityInputTagPressed`
- `ETriggerEvent::Completed` → `AbilityInputTagReleased`
- `ETriggerEvent::Canceled` → `AbilityInputTagReleased`

Called automatically by `UMyraPawnExtensionComponent` — you don't need to call this manually if you use `UMyraPawnData`.

**`ActivateAbilityByTag(ASC, InputTag)`** → `bool`

Blueprint-callable. Tries to activate abilities matching `InputTag` and returns `true` if any succeeded.

**`ReleaseAbilityByTag(ASC, InputTag)`**

Blueprint-callable. Signals input-released to active abilities matching `InputTag`.

### Template helper (C++ only)

**`BindNativeAction<UserClass, FuncType>(...)`**

Binds a native (non-ability) input action from the config to any member function:

```cpp
UMyraInputComponent::BindNativeAction(
    InputComponent,
    InputConfig,
    FGameplayTag::RequestGameplayTag("Myra.Input.Move"),
    ETriggerEvent::Triggered,
    this,
    &AMyPlayerCharacter::HandleMove);
```

---

## Input Mapping Contexts

Add `UInputMappingContext` assets to the `DefaultInputMappings` array on your `UMyraPawnData`. `UMyraPawnExtensionComponent` registers them with `UEnhancedInputLocalPlayerSubsystem` when the pawn becomes locally controlled, and removes them when the pawn is uninitialised.

---

## Bind Order

`UMyraPawnExtensionComponent::TryInitializePlayerInput()` runs input setup when **all** of these are true:

1. `bPawnReadyToInitialize` is set (avatar is ready and ASC is resolved).
2. The pawn is locally controlled.
3. A `UPlayerController` with a valid `ULocalPlayer` is available.

This means input binding happens correctly even if `SetupPlayerInputComponent` is called before the ASC is ready.
