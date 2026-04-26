# Input System

Myra bridges **Unreal's Enhanced Input system** and the **Gameplay Ability System** using Gameplay Tags. Each input action maps to a tag; that tag is forwarded to the ASC, which activates any ability that was granted with a matching `InputTag`.

---

## Overview

```
Enhanced Input Action (button press)
        │
        ▼
  UMyraInputConfig
  (maps Action → GameplayTag)
        │
        ▼
  UMyraInputComponent / UMyraPawnExtensionComponent
  (binds actions at runtime from InputConfig)
        │
        ▼
  UMyraAbilitySystemComponent::AbilityInputTagPressed(Tag)
        │
        ▼
  Ability whose DynamicSpecSourceTags contain that Tag
  → TryActivateAbility()
```

---

## UMyraInputConfig

A **Data Asset** that maps Enhanced Input `UInputAction` assets to Gameplay Tags. Split into two categories:

| Array | Purpose |
|---|---|
| `NativeInputActions` | Actions handled by pawn / controller code (e.g. Move, Look, Jump). Bound with `BindNativeAction` from character C++. |
| `AbilityInputActions` | Actions that forward their tag to the Ability System. Bound automatically by `UMyraPawnExtensionComponent`. |

### Creating an Input Config Asset

1. In the Content Browser, right-click → **Myra → Input Config**.
2. Name the asset (e.g. `DA_InputConfig_Player`).
3. For each Enhanced Input action asset, add an entry to the appropriate array and assign the corresponding Gameplay Tag.

### Example Entries

| Input Action | Tag | Category |
|---|---|---|
| `IA_Move` | `Myra.Input.Native.Move` | Native |
| `IA_Look` | `Myra.Input.Native.Look` | Native |
| `IA_Jump` | `Myra.Input.Ability.Slot3` | Ability |
| `IA_PrimaryAttack` | `Myra.Input.Ability.Slot1` | Ability |

### Helper Functions

```cpp
const UInputAction* FindNativeInputActionForTag(const FGameplayTag& InputTag, bool bLogIfNotFound) const;
const UInputAction* FindAbilityInputActionForTag(const FGameplayTag& InputTag, bool bLogIfNotFound) const;
```

---

## UMyraInputComponent

A thin wrapper around `UEnhancedInputComponent`. You can set it as the project's default input component class, but using it is optional — the static helpers work with a regular `UEnhancedInputComponent` too.

### Static Helpers (Blueprint-callable)

```cpp
static void ActivateAbilityByTag(UMyraAbilitySystemComponent* ASC, FGameplayTag InputTag);
static void ReleaseAbilityByTag(UMyraAbilitySystemComponent* ASC, FGameplayTag InputTag);
```

Call these from any Blueprint input event to manually forward press / release to the ASC.

### BindAbilityActions (C++ static)

```cpp
static void BindAbilityActions(
    UEnhancedInputComponent* InputComponent,
    const UMyraInputConfig* InputConfig,
    UMyraAbilitySystemComponent* ASC,
    TArray<uint32>& OutBindHandles);
```

Iterates all `AbilityInputActions` in `InputConfig`, binds each action's Started and Completed/Canceled triggers to `AbilityInputTagPressed` / `AbilityInputTagReleased` on the ASC. The returned handle array is used later to remove the bindings.

### BindNativeAction (C++ template)

```cpp
template <class UserClass, typename FuncType>
static bool BindNativeAction(
    UEnhancedInputComponent* InputComponent,
    const UMyraInputConfig* InputConfig,
    const FGameplayTag& InputTag,
    ETriggerEvent TriggerEvent,
    UserClass* Object,
    FuncType Func,
    bool bLogIfNotFound = true);
```

Looks up the native action for `InputTag` and binds it to `Object->Func`. Returns `false` if the tag is not found in `InputConfig`.

---

## Automatic Binding via PawnExtensionComponent

In the normal Myra workflow you do **not** call `BindAbilityActions` manually. `UMyraPawnExtensionComponent::SetupPlayerInputComponent` does it for you using the `InputConfig` from `UMyraPawnData`.

The bindings are removed and re-applied cleanly on un-possession and re-possession.

---

## Built-in Input Tags

Myra pre-declares these native Gameplay Tags for ability slots and common actions:

| Tag | Purpose |
|---|---|
| `Myra.Input.Ability.Slot1` | Primary attack / ability slot 1 |
| `Myra.Input.Ability.Slot2` | Secondary attack / ability slot 2 |
| `Myra.Input.Ability.Slot3` | Ultimate / ability slot 3 |
| `Myra.Input.Ability.Slot4` | Ability slot 4 |
| `Myra.Input.Ability.Confirm` | Confirm an ability target (e.g. confirm AoE placement) |
| `Myra.Input.Ability.Cancel` | Cancel an ability mid-execution |

You are not required to use these tags — they are provided as a convenient starting point. Any custom `FGameplayTag` works as an ability input tag.

---

## Input Config Assignment

Assign your `UMyraInputConfig` asset to the `InputConfig` field on your `UMyraPawnData` asset. The Pawn Extension Component will pick it up automatically.
