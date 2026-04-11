# Troubleshooting

This guide covers the most common issues encountered when working with the MyraStarter project and the Gameplay Ability System (GAS) in UE5. Each section provides symptoms, likely causes, and step-by-step solutions.

---

## Table of Contents

- [Compilation Issues](#compilation-issues)
- [Ability Issues](#ability-issues)
- [Attribute Issues](#attribute-issues)
- [Input Issues](#input-issues)
- [Replication Issues](#replication-issues)
- [Effect Issues](#effect-issues)
- [General Debugging](#general-debugging)
- [When to Ask for Help](#when-to-ask-for-help)

---

## Compilation Issues

### Can't Find Myra Classes

**Symptoms:**
- IntelliSense or the compiler reports `unrecognized type` or `unknown class` errors for Myra classes.
- Blueprints cannot find Myra parent classes.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Module not loaded | Ensure the Myra module is listed in your project's `.Target.cs` file under `ExtraModuleNames`. |
| Generated code out of date | Run **GenerateProjectFiles.bat**, then rebuild the solution from Visual Studio or Rider. |
| Include paths missing | Verify `#include "MyraCore.h"` or the specific module header is present in your source files. |
| Plugin not enabled | Check **Edit > Plugins** and confirm the Myra plugin is enabled and the editor has been restarted. |

**Checklist:**
- [ ] Plugin is enabled in the Plugins menu
- [ ] Module is referenced in `.Target.cs`
- [ ] `GenerateProjectFiles.bat` has been run after adding new modules
- [ ] Solution has been rebuilt with no errors
- [ ] Editor has been restarted after enabling the plugin

### Missing Dependencies

**Symptoms:**
- Build fails with `unresolved external symbol` errors.
- Linker errors referencing GAS or Myra symbols.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Missing module dependency | Add `"GameplayAbilities"`, `"GameplayTags"`, and `"GameplayTasks"` to your module's `PublicDependencyModuleNames` in `*.Build.cs`. |
| Myra module not in dependencies | Add `"MyraCore"` (or the specific Myra module name) to `PublicDependencyModuleNames`. |
| Private vs. public visibility | If only your module needs the dependency, use `PrivateDependencyModuleNames`. If other modules include it, use `PublicDependencyModuleNames`. |

**Example `*.Build.cs` configuration:**

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "GameplayAbilities",
    "GameplayTags",
    "GameplayTasks",
    "MyraCore"
});
```

### Mac NetCore Issue

**Symptoms:**
- On macOS, builds fail with errors related to `NetCore` or networking modules.

**Solution:**
The `NetCore` module is Windows-only. On macOS, exclude it from your build configuration:

```csharp
if (Target.Platform != UnrealTargetPlatform.Mac)
{
    PublicDependencyModuleNames.Add("NetCore");
}
```

Alternatively, use conditional compilation in code that references platform-specific networking features.

---

## Ability Issues

### Ability Doesn't Activate

**Symptoms:**
- Pressing the input key does nothing.
- `TryActivateAbility` returns `false`.

**Diagnostic Steps:**

1. **Check AbilitySet Granting:**
   - Verify the `GameplayAbilitySet` is assigned to the character's `AbilitySystemComponent` (ASC).
   - Confirm the ability is listed in the set with a valid input tag.

2. **Check Input Binding:**
   - Open the ASC or Character blueprint and verify the input tag matches the input action being triggered.
   - Use `ShowDebug AbilitySystem` to see if the ability is listed under "Granted Abilities."

3. **Check Activation Policy:**
   - If the ability uses `OnGiven` policy, it activates automatically when granted.
   - If it uses `OnInputPressed` or similar, confirm the input event is firing.

4. **Check Ability Tags:**
   - Verify `Activation Owned Tags` and `Activation Blocked Tags` are not preventing activation.
   - Use `GetOwnedGameplayTags` in a debug print to confirm tag state.

**Checklist:**
- [ ] Ability is in a GameplayAbilitySet
- [ ] AbilitySet is assigned to the ASC
- [ ] Input tag matches between AbilitySet and Input Action
- [ ] No blocking tags are present on the ASC
- [ ] Ability `CanActivateAbility` returns `true` (check with `ShowDebug AbilitySystem`)
- [ ] Cost and cooldown are not preventing activation

### Ability Ends Immediately

**Symptoms:**
- Ability activates but ends before completing its logic.
- `EndAbility` is called prematurely.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| No `Wait` node for async tasks | If your ability fires projectiles or applies effects over time, use an `AbilityTask` (e.g., `WaitGameplayEvent`, `WaitDelay`) and do **not** call `EndAbility` until the task completes. |
| `EndAbility` called too early | Ensure `EndAbility` is only called in the appropriate completion or cancellation events, not at the end of `ActivateAbility`. |
| Ability is `Instanced Per Actor` but state is shared | If multiple activations share state, one activation ending may end all. Use `Instanced Per Execution` for abilities that can overlap. |
| Cancelled by another ability | Check if another ability's `Cancel Abilities With Tag` is targeting this ability. |

### Cooldowns Don't Work

**Symptoms:**
- Ability can be spammed with no cooldown delay.
- Cooldown UI does not update.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Cooldown GameplayEffect not assigned | In the ability details, assign a valid `Cooldown GameplayEffect` class. |
| Cooldown effect missing duration | The cooldown GameplayEffect must have a `Duration` (not `Instant`). Set a `Cooldown` tag in the effect's `GameplayTag` section. |
| Cooldown tag mismatch | The ability's `Cooldown Tag` must match the tag granted by the cooldown GameplayEffect. |
| Cooldown not replicated | Ensure the ASC has `Replication Mode` set correctly (see [Replication Issues](#replication-issues)). |

**Cooldown GameplayEffect Setup:**

```
GameplayEffect: GE_Cooldown_Fire
  - Duration: 2.0 seconds
  - Modifiers: (none needed for pure cooldown)
  - GameplayTags:
      - Cooldown Tag: "Ability.Fire.Cooldown"
  - Immunity: (optional)
```

In the ability:
```
Cooldown GameplayEffect: GE_Cooldown_Fire
Cooldown Tag: "Ability.Fire.Cooldown"
```

### Costs Not Deducted

**Symptoms:**
- Ability activates but mana/stamina/energy is not consumed.
- Ability activates even when the cost cannot be paid.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Cost GameplayEffect not assigned | Assign a cost GameplayEffect in the ability details. |
| Cost effect is not Instant | Cost GameplayEffects must be `Instant` duration, not `Duration` or `Infinite`. |
| Attribute not defined | Verify the attribute referenced in the cost effect exists in your `AttributeSet`. |
| Cost not validated before activation | Use `CanActivateAbility` checks -- the GAS automatically checks if the attribute value is sufficient for an instant cost effect. |

---

## Attribute Issues

### Attributes Show 0

**Symptoms:**
- Health, mana, or other attributes display as `0` in the UI or debug output.
- `GetFloatAttribute` returns `0.0`.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| AttributeSet not created/assigned | Ensure a subclass of `UMyraAttributeSet` (or your custom AttributeSet) is created and assigned to the ASC. |
| Default values not set | Set base values in the character's `PostInitializeAttributes` or via an `Infinite` GameplayEffect applied at game start. |
| Attribute names don't match | Verify the `UPROPERTY(meta = (HideInDetailsPanel))` attribute definitions use the exact same names as referenced in GameplayEffects. |
| Initialization order | Attributes are initialized after `BeginPlay`. If reading too early, you will get defaults. Use `PostAttributeChange` or delay the read. |

### Attributes Don't Replicate

**Symptoms:**
- Server shows correct attribute values, but clients show stale or default values.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| ASC Replication Mode is `NoRep` | Set the ASC's `Replication Mode` to `Mixed` (recommended for multiplayer) or `Full`. See [Replication Issues](#replication-issues). |
| AttributeSet not replicating | Verify the AttributeSet class is properly registered with the ASC. The ASC automatically replicates attributes from registered sets. |
| Attribute not defined with correct macros | Use `ATTRIBUTE_ACCESSORS` macro in your AttributeSet header to generate proper getter/setter functions. |

**Example AttributeSet attribute definition:**

```cpp
// MyraAttributeSet.h
ATTRIBUTE_ACCESSORS(UMyraAttributeSet, Health)
ATTRIBUTE_ACCESSORS(UMyraAttributeSet, MaxHealth)
ATTRIBUTE_ACCESSORS(UMyraAttributeSet, Mana)
ATTRIBUTE_ACCESSORS(UMyraAttributeSet, MaxMana)
```

### Attribute Changes Not Reflected in UI

**Symptoms:**
- Attribute value changes in gameplay but the HUD/widget does not update.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| UI not bound to ASC | Bind the UI to the ASC using `GetGameplayAttributeValueChangeDelegate` instead of polling. |
| Widget not updated on delegate | Connect to `AttributeSet->OnAttributeChanged` (or the specific attribute's value change delegate) and update the widget. |
| UI running on wrong player | Ensure the widget is created for the locally controlled player, not the server player state. |
| Threading/timing issue | Attribute changes may occur during tick. Use `OnGameplayAttributeValueChange` rather than reading in `Tick`. |

**Blueprint pattern for UI binding:**

```
Event BeginPlay
  -> Get ASC from Player Character
  -> Bind to "OnHealthChanged" delegate
     -> Event: UpdateHealthWidget(NewValue)
```

---

## Input Issues

### Input Not Working on Client

**Symptoms:**
- Abilities activate correctly on the server but not on client machines in a multiplayer session.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Input not replicated | GAS input is designed to activate on the **locally controlled** instance. Ensure abilities are activated from the client's ASC, not directly on the server. |
| Input mapping context missing | Verify the `InputMappingContext` is added to the local player's `EnhancedInputLocalPlayerSubsystem`. |
| Input action not bound in AbilitySet | Confirm the ability's input tag is listed in the GameplayAbilitySet with the correct tag. |
| Enhanced Input not enabled | Check that Enhanced Input is enabled in **Project Settings > Input**. |

**Checklist:**
- [ ] InputMappingContext is added on the client
- [ ] Ability input tags match Enhanced Input actions
- [ ] ASC is replicating (Mixed or Full mode)
- [ ] Ability is granted to the client's ASC
- [ ] Test with `ShowDebug AbilitySystem` on the client

### Multiple Abilities on Same Key

**Symptoms:**
- Pressing one key activates multiple abilities.
- Only one ability activates when multiple should.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Same input tag on multiple abilities | Each ability that should be independently activated needs a unique input tag. If abilities share a tag, only the first matching ability will activate. |
| Input event fires multiple times | Check the input action's trigger type. Use `Triggered` for sustained input or `Completed` for press-and-release. |
| Ability priority/conflict | Use `Ability Tags` and `Cancel/Block Abilities With Tags` to manage which ability takes priority. |

### Input Works in Single-Player but Not Multiplayer

**Symptoms:**
- Everything works in PIE (1 player), but abilities do not activate in a listen server or dedicated server setup.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Input processed on server instead of client | In GAS, abilities should be activated from the **locally controlled** pawn's ASC. The server will receive the activation RPC. Do not force server-side activation. |
| Player Controller not possessed correctly | Verify the client's Player Controller has properly possessed the pawn and the ASC is initialized on the correct actor. |
| Network role mismatch | Check that `GetLocalRole() == ROLE_AutonomousProxy` on the client before attempting input-driven activation. |

---

## Replication Issues

### Server-Client Desync

**Symptoms:**
- Client and server show different game states (positions, health, ability states).
- Rubber-banding or incorrect ability outcomes.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Ability logic running on client only | Game-changing logic (damage, attribute changes) must execute on the **server**. Use ability tasks that replicate, or mark critical logic as `Server` RPCs. |
| Missing replication on custom properties | Any custom variable that affects gameplay must be replicated via `DOREPLIFETIME` or `ReplicatedUsing`. |
| Prediction not configured | If using predicted abilities, ensure `PredictionKey` is properly passed through all ability tasks. |

### Attributes Not Replicating

See [Attributes Don't Replicate](#attributes-dont-replicate) above. Key points:
- Set ASC `Replication Mode` to `Mixed` for multiplayer.
- Ensure attributes are defined with `ATTRIBUTE_ACCESSORS`.
- Verify the ASC is initialized on a replicated actor (Character or PlayerState).

### Abilities Only Working on Server

**Symptoms:**
- Ability activates on the server but the client sees no effect (no VFX, no sound, no UI update).

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Visuals spawned only on server | Use `SpawnActor` with proper replication, or use `AbilityTask_NetworkSyncPoint` to ensure visuals are spawned on the client. |
| UI updates not sent to client | Bind UI to the client's ASC. Attribute change delegates fire on all machines if replication is configured correctly. |
| GameplayEffects applied only on server | Apply GameplayEffects through the ASC -- they will replicate to clients automatically if the ASC is replicating. |

**Recommended pattern for networked abilities:**

```
ActivateAbility (runs on activating machine)
  -> WaitForNetworkSyncPoint (Server)
     -> Apply GameplayEffect (replicates to clients)
  -> WaitForNetworkSyncPoint (Client)
     -> Spawn VFX/Sound (locally)
  -> EndAbility
```

---

## Effect Issues

### Damage Not Applying

**Symptoms:**
- A damage GameplayEffect is applied but the target's health does not decrease.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Effect applied to wrong ASC | Verify the `ApplyGameplayEffectTo` target is the intended recipient's ASC, not the attacker's. |
| Attribute reference incorrect | The damage effect must modify the correct attribute (e.g., `Health`). Check the attribute name matches exactly. |
| Effect magnitude is 0 | Verify the GameplayEffect's modifier has a non-zero value or a valid calculation class. |
| Immunity or resistance blocking | Check the target's ASC for immunity tags or a resistance GameplayEffect that negates damage. |
| Effect not applied with proper duration | For instant damage, use `Instant` duration. For damage-over-time, use `Duration` with periodic execution. |

**Debugging damage:**

```
// Console command
ShowDebug AbilitySystem

// Look for:
// - Applied GameplayEffects on target ASC
// - Health attribute value before and after
// - Any active immunities
```

### Healing Not Working

**Symptoms:**
- A healing GameplayEffect is applied but health does not increase.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Positive modifier on wrong attribute | Ensure the effect modifies `Health` with a positive `Add` or `Override` operation. |
| Health capped at MaxHealth | Some implementations clamp health to MaxHealth. Verify the heal amount is within the valid range. |
| Effect duration wrong | Healing should typically be `Instant` for burst heals or `Duration` with periodic ticks for HoT (heal over time). |
| Calculation class missing | If using a custom calculation (e.g., scaling with an attribute), verify the `GameplayEffectExecutionCalculation` class is assigned and returns the correct value. |

### Effects Stacking Incorrectly

**Symptoms:**
- Multiple instances of the same effect stack when they should not.
- Effects fail to stack when stacking is intended.

**Causes and Solutions:**

| Cause | Solution |
|-------|----------|
| Stack settings not configured | In the GameplayEffect, set `Stacking`: `Stack Type` (None, Aggregate by Source, Aggregate by Target, etc.), `Stack Limit Count`, and `Stack Duration Refresh Policy`. |
| Stack tag not unique | If stacking by source, each source should apply its own unique tag. |
| Duration refresh not intended | `Refresh Duration` on stack will extend the effect's duration. Use `Never Refresh` if each instance should have its own timer. |

**Stacking configuration example:**

```
GameplayEffect: GE_Buff_Speed
  Duration: 10 seconds
  Stacking:
    - Stack Type: Aggregate by Source
    - Stack Limit Count: 3
    - Stack Duration Refresh Policy: Refresh Duration
    - Stack Period Refresh Policy: No Refresh
    - Stack Expiration Policy: Clear Existing Stack
```

---

## General Debugging

### Using the GAS Debug Commands

The following console commands are essential for debugging GAS:

| Command | Description |
|---------|-------------|
| `ShowDebug AbilitySystem` | Displays the full GAS state for the local player's ASC, including granted abilities, active effects, and attribute values. |
| `ShowDebug AbilitySystem 1` | Simplified view -- shows only key information. |
| `GameplayDebugger` | Press `'` (apostrophe) in-game to open the Gameplay Debugger. Enable GAS categories. |
| `ListAbilities` | Lists all abilities currently granted to the ASC. |
| `ListEffects` | Lists all active GameplayEffects on the ASC. |
| `ListTags` | Lists all owned GameplayTags on the ASC. |

**Using the Gameplay Debugger:**
1. Press `'` to toggle the Gameplay Debugger
2. Press `1-5` to cycle categories
3. Press `Shift + 1-5` to enable GAS-specific categories
4. Look for ability activations, effect applications, and tag changes

### Checking ASC State

To inspect the AbilitySystemComponent at runtime:

**In Blueprints:**
```
Get Owned GameTags        -> Returns all tags currently on the ASC
Get Active Effects        -> Returns all active GameplayEffects
Get Activated Abilities   -> Returns all abilities that can be activated
```

**In C++:**
```cpp
// Get all owned tags
FGameplayTagContainer OwnedTags;
ASC->GetOwnedGameplayTags(OwnedTags);

// Check if a specific tag is owned
bool bHasTag = ASC->HasMatchingGameplayTag(FGameplayTag::RequestGameplayTag("Tag.Name"));

// Check if an ability is granted
bool bHasAbility = ASC->FindAbilitySpecFromClass(AbilityClass) != nullptr;

// Get attribute value
float Health = ASC->GetNumericAttribute(HealthAttribute);
```

### Viewing Granted Abilities

To see which abilities are currently available to a character:

1. Run the game in PIE
2. Open the console (`~`) and type `ShowDebug AbilitySystem`
3. Look for the **Abilities** section in the debug overlay
4. Each entry shows: ability name, input tag, activation policy, and current state

**Alternatively, in Blueprint:**
```
Event BeginPlay
  -> Delay 1 second (wait for initialization)
  -> Get Activated Abilities (from ASC)
  -> Print each ability name to screen
```

### Monitoring Attribute Changes

To track attribute changes in real time:

**Blueprint approach:**
```
Get AttributeSet
  -> Bind to OnHealthChanged delegate
     -> On change: Print "Health: {OldValue} -> {NewValue}"
```

**C++ approach:**
```cpp
ASC->GetGameplayAttributeValueChangeDelegate(
    AttributeHealth)
    .AddUObject(this, &UMyClass::OnHealthChanged);

void UMyClass::OnHealthChanged(const FOnAttributeChangeData& Data)
{
    UE_LOG(LogTemp, Log, TEXT("Health changed: %f -> %f"), 
        Data.OldValue, Data.NewValue);
}
```

---

## When to Ask for Help

If you have exhausted the troubleshooting steps above and are still experiencing issues, reach out to the community.

### Where to Get Help

| Platform | Link | Purpose |
|----------|------|---------|
| **Discord** | Join the Myra community Discord server | Real-time help, discussions, and community support |
| **GitHub Issues** | [MyraStarter GitHub Issues](https://github.com/issues) | Bug reports, feature requests, and tracked discussions |
| **UE Forums** | Unreal Engine Official Forums | General GAS and UE5 questions |

### What Information to Include

When asking for help, provide the following to get the fastest response:

**Required:**
- [ ] **UE5 Version** (e.g., 5.3.2)
- [ ] **Myra/Plugin Version** (commit hash or release tag)
- [ ] **Platform** (Windows, Mac, Linux)
- [ ] **Single-player or Multiplayer** (listen server, dedicated server, etc.)

**Include When Applicable:**
- [ ] Screenshots or descriptions of the issue
- [ ] Relevant Blueprint screenshots or C++ code snippets
- [ ] `ShowDebug AbilitySystem` output
- [ ] Console/log output showing errors or warnings
- [ ] Steps to reproduce the issue
- [ ] What you have already tried

**Example bug report format:**

```
**Issue:** Ability "Fireball" does not apply damage to enemies.

**Environment:**
- UE5: 5.3.2
- Myra: Commit abc1234
- Platform: Windows
- Multiplayer: Listen server

**Steps to Reproduce:**
1. Play as character with Fireball ability
2. Cast Fireball on enemy
3. Observe: VFX plays, but enemy health does not decrease

**What I've Tried:**
- Verified damage GameplayEffect is assigned to the ability
- Confirmed effect targets enemy ASC (not self)
- Checked ShowDebug - effect appears in "Applied Effects" list
- Health attribute does not change

**Logs/Attachments:**
[Attach screenshot of ability setup, debug output, and relevant code]
```

---

## Quick Reference: Debugging Checklist

Use this checklist when investigating any GAS-related issue:

- [ ] Is the plugin enabled and loaded?
- [ ] Are all modules compiled with no errors?
- [ ] Is the ASC initialized on the correct actor?
- [ ] Is the ASC replication mode set to Mixed (for multiplayer)?
- [ ] Are abilities granted via AbilitySets?
- [ ] Do input tags match between AbilitySet and Input Actions?
- [ ] Are GameplayTags correctly defined and not conflicting?
- [ ] Are GameplayEffects configured with the right duration type?
- [ ] Do attributes exist and have default values set?
- [ ] Is the UI bound to the correct ASC (locally controlled)?
- [ ] Have you tested in both single-player and multiplayer?
- [ ] Have you checked `ShowDebug AbilitySystem` output?
- [ ] Have you reviewed the log for warnings or errors?

If all items above check out and the issue persists, it is time to [ask for help](#when-to-ask-for-help).
