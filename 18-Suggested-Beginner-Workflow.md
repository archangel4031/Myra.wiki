# Suggested Beginner Workflow

This guide provides a structured learning path for newcomers to the MyraStarter project and the Gameplay Ability System (GAS) in UE5. It is designed to take you from zero knowledge to a working combat system over approximately 15+ days of focused learning.

---

## Table of Contents

- [Phase 1: Understanding (Days 1-2)](#phase-1-understanding-days-1-2)
- [Phase 2: Basic Setup (Days 3-5)](#phase-2-basic-setup-days-3-5)
- [Phase 3: Attributes & Effects (Days 6-10)](#phase-3-attributes--effects-days-6-10)
- [Phase 4: Input & UI (Days 11-14)](#phase-4-input--ui-days-11-14)
- [Phase 5: Advanced (Days 15+)](#phase-5-advanced-days-15)
- [Tips for Success](#tips-for-success)
- [Common Beginner Mistakes to Avoid](#common-beginner-mistakes-to-avoid)
- [When to Move to the Next Phase](#when-to-move-to-the-next-phase)

---

## Phase 1: Understanding (Days 1-2)

**Goal:** Build a mental model of how GAS works and how MyraStarter is organized.

### Watch Tutorial Series

Start with the official or community-recommended GAS tutorials. These will give you the foundational knowledge needed to work with MyraStarter effectively.

**Recommended viewing order:**

| Resource | Topic | Time |
|----------|-------|------|
| Unreal Engine Official Documentation | GAS overview | 1-2 hours |
| Matt Aspland's GAS YouTube series | Comprehensive GAS walkthrough | 4-6 hours |
| MyraStarter-specific videos (if available) | Project-specific setup | 1-2 hours |

**Key concepts to understand after watching:**

- [ ] What is an **Ability System Component (ASC)** and where does it live?
- [ ] What is a **GameplayAbility** and how does it activate?
- [ ] What is a **GameplayEffect** and what are the three duration types (Instant, Duration, Infinite)?
- [ ] What are **GameplayTags** and how are they used for filtering and state?
- [ ] What is an **AttributeSet** and how are attributes defined?
- [ ] What is the difference between **server authority** and **client prediction**?

### Read Core Concepts

Review the following documentation pages in this wiki:

| Page | Why Read It |
|------|-------------|
| Core Concepts | Understand the GAS architecture and terminology |
| Quick Start | See the high-level setup process |
| Architecture Overview | Learn how Myra organizes GAS components |

**Reading checklist:**
- [ ] Read the Core Concepts page
- [ ] Read the Quick Start page
- [ ] Review the project's existing Blueprints and C++ classes

### Explore the MyraStarter Project

Open the project in the Unreal Editor and explore its structure without making any changes.

**What to look at:**

| Area | What to Study |
|------|---------------|
| `Content/` folder | Browse the folder structure in the Content Browser |
| Character Blueprint | Find the ASC and see how it is configured |
| GameplayAbilitySet | Open the default ability set and examine the entries |
| Abilities | Open each ability blueprint and trace the activation flow |
| AttributeSet | Look at the defined attributes and their default values |
| GameplayEffects | Open a few effects and study their configuration |

**Exploration exercises:**
1. Create a blank document and draw a diagram of how the character, ASC, AbilitySets, and Abilities connect.
2. Open the default character's ability list and write down each ability's input tag.
3. Find at least one example of each GameplayEffect duration type (Instant, Duration, Infinite).

---

## Phase 2: Basic Setup (Days 3-5)

**Goal:** Get the project running and create your first working ability.

### Follow the Quick Start Guide

1. Open the MyraStarter project in UE5.
2. Ensure all plugins are enabled (**Edit > Plugins**).
3. Compile the project if prompted.
4. Open the default map and press **Play**.
5. Verify the character moves and basic abilities work.

**Checklist:**
- [ ] Project opens without errors
- [ ] All plugins are enabled
- [ ] Code compiles successfully
- [ ] Default map loads and plays
- [ ] Character moves and responds to input

### Create a Simple Ability

Build a basic ability from scratch to practice the workflow.

**Exercise: Create a "Dash" Ability**

This ability teleports the character forward a short distance. It is simple, has no cost or cooldown, and teaches the activation flow.

**Steps:**

| Step | Action |
|------|--------|
| 1 | Create a new Blueprint class that inherits from `GameplayAbility` (or the Myra ability base class) |
| 2 | Name it `GA_Dash` |
| 3 | In the `ActivateAbility` event, add a trace or vector calculation to determine the dash destination |
| 4 | Teleport the character using `TeleportTo` or `SetActorLocation` |
| 5 | Call `EndAbility` after the teleport completes |
| 6 | Add the ability to the character's `GameplayAbilitySet` with an input tag (e.g., `Ability.Dash`) |
| 7 | Bind the input tag to an Input Action in the Enhanced Input system |
| 8 | Test in PIE |

**Expected outcome:** Pressing the assigned key teleports the character forward.

### Test Ability Activation

After creating the ability, verify it works correctly.

**Testing checklist:**
- [ ] Ability appears in `ShowDebug AbilitySystem` under Granted Abilities
- [ ] Pressing the input key activates the ability
- [ ] Character teleports to the expected location
- [ ] No errors appear in the Output Log
- [ ] Ability ends cleanly (no hanging state)

**If it doesn't work:**
- Check the [Troubleshooting guide](17-Troubleshooting.md#ability-doesnt-activate) for ability activation issues.
- Verify the input tag matches exactly between the AbilitySet and the Input Action.
- Use `Print String` nodes in the ability blueprint to trace execution flow.

---

## Phase 3: Attributes & Effects (Days 6-10)

**Goal:** Create custom attributes, build damage and healing effects, and test a complete combat flow.

### Create Custom Attributes

If the starter project does not already include them, add the attributes you need for your game.

**Common attributes to define:**

| Attribute | Description | Base Value Example |
|-----------|-------------|-------------------|
| `Health` | Current hit points | 100.0 |
| `MaxHealth` | Maximum hit points | 100.0 |
| `Mana` | Current resource for abilities | 50.0 |
| `MaxMana` | Maximum resource | 50.0 |
| `AttackPower` | Damage scaling stat | 10.0 |
| `Defense` | Damage reduction stat | 5.0 |

**How to add an attribute:**

In C++ (in your `AttributeSet` class):
```cpp
// Header
UPROPERTY(EditAnywhere, Category = "Health", BlueprintReadOnly, ReplicatedUsing = OnRep_Health)
FGameplayAttributeData Health;
ATTRIBUTE_ACCESSORS(UMyraAttributeSet, Health)

// And the replication callback
UFUNCTION()
void OnRep_Health(const FGameplayAttributeData& OldHealth);
```

**Verification:**
- [ ] Attributes appear in the ASC's attribute list
- [ ] Default values are set (not 0)
- [ ] `GetFloatAttribute(Health)` returns the expected value
- [ ] Attributes replicate to clients (if multiplayer)

### Build Damage Effect

Create a GameplayEffect that reduces the target's health.

**Configuration:**

```
GameplayEffect: GE_Damage_Basic
  Duration: Instant
  Modifiers:
    - Attribute: Health
    - Modifier Op: Add_Base
    - Magnitude: -20.0 (negative value = damage)
  Execution Calculation: (optional) GEExec_Damage for scaling
  GameplayTags:
    - Asset Tag: Effect.Damage
```

**Testing the damage effect:**
1. Create a test ability that applies `GE_Damage_Basic` to a target.
2. Set up two characters (attacker and target).
3. Activate the ability and verify the target's health decreases.
4. Check with `ShowDebug AbilitySystem` that the effect was applied.

### Build Healing Effect

Create a GameplayEffect that increases the target's health.

**Configuration:**

```
GameplayEffect: GE_Heal_Basic
  Duration: Instant
  Modifiers:
    - Attribute: Health
    - Modifier Op: Add_Base
    - Magnitude: 25.0 (positive value = healing)
  GameplayTags:
    - Asset Tag: Effect.Heal
```

**Important:** Ensure that healing does not push health above `MaxHealth`. If your project has a clamp mechanic, verify it works correctly.

### Test Combat Flow

Put damage and healing together into a playable loop.

**Test scenario:**

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Character starts with 100 Health | Health displays as 100 |
| 2 | Activate damage ability on self (or take damage from enemy) | Health decreases by damage amount |
| 3 | Activate healing ability | Health increases by heal amount |
| 4 | Take damage until health reaches 0 | Character should enter death/downed state |
| 5 | Heal after being at 0 | Health recovers if not dead |

**Combat flow checklist:**
- [ ] Damage reduces health correctly
- [ ] Healing increases health correctly
- [ ] Health does not exceed MaxHealth (if clamped)
- [ ] Health does not go below 0 (if clamped)
- [ ] No errors in the Output Log
- [ ] In multiplayer: both server and client see the same health values

---

## Phase 4: Input & UI (Days 11-14)

**Goal:** Connect input to abilities and create visual feedback through HUD widgets.

### Bind Input to Abilities

Ensure each ability is activated by a distinct input action.

**Input binding workflow:**

| Step | Action |
|------|--------|
| 1 | Open **Project Settings > Input** and verify Enhanced Input is enabled |
| 2 | Create or verify Input Actions for each ability (e.g., `IA_Attack`, `IA_Dash`, `IA_Heal`) |
| 3 | Create or verify an Input Mapping Context (e.g., `IMC_Player`) |
| 4 | Add the Input Mapping Context to the player's `EnhancedInputLocalPlayerSubsystem` |
| 5 | In each ability's entry in the `GameplayAbilitySet`, set the `Input Tag` to match the corresponding Input Action |
| 6 | Test each ability individually |

**Input mapping example:**

```
Input Mapping Context: IMC_Player
  - IA_Attack    (Key: Left Mouse Button)  -> Tag: "Ability.Attack"
  - IA_Dash      (Key: Left Shift)         -> Tag: "Ability.Dash"
  - IA_Heal      (Key: Q)                  -> Tag: "Ability.Heal"
  - IA_Ultimate  (Key: R)                  -> Tag: "Ability.Ultimate"
```

### Create Health Bar UI

Build a widget that displays the character's current health.

**Widget structure:**

```
Widget: WBP_HealthBar
  - Canvas Panel
    - Background (Image: dark bar)
    - Health Bar  (Image: green bar, width bound to Health %)
    - Health Text (Text: "80 / 100")
```

**Binding logic:**
1. Get a reference to the character's ASC.
2. Bind to the `OnHealthChanged` delegate (or `OnGameplayAttributeValueChange` for Health).
3. On each change, update the health bar width and text.
4. Calculate percentage: `Current Health / Max Health * 100`.

**Blueprint event flow:**
```
Event Construct
  -> Get Player Character
  -> Get ASC
  -> Bind to GetGameplayAttributeValueChangeDelegate(Health)
     -> Event: UpdateHealthBar(NewValue, MaxValue)

Event UpdateHealthBar
  -> HealthPercent = NewValue / MaxValue * 100
  -> Set Health Bar Width = HealthPercent
  -> Set Health Text = "{NewValue} / {MaxValue}"
```

### Create Mana Bar UI

Follow the same pattern as the health bar, but bind to the `Mana` and `MaxMana` attributes.

**Differences from health bar:**

| Aspect | Health Bar | Mana Bar |
|--------|-----------|----------|
| Attribute | Health / MaxHealth | Mana / MaxMana |
| Color | Green (or red) | Blue |
| Behavior | Decreases on damage | Decreases on ability use |

**Mana bar checklist:**
- [ ] Widget displays current and maximum mana
- [ ] Bar width updates when mana changes
- [ ] Color changes when mana is low (optional visual polish)
- [ ] Widget updates when abilities consume mana

### Test Complete Loop

Put input, abilities, and UI together into a fully interactive experience.

**Complete loop test:**

| Step | Action | Verification |
|------|--------|-------------|
| 1 | Spawn character | Health and mana bars display correct values |
| 2 | Press attack key | Ability activates, damage effect applies, target health bar updates |
| 3 | Press heal key | Ability activates, heal effect applies, health bar updates |
| 4 | Press dash key | Ability activates, character teleports |
| 5 | Repeatedly use abilities | Mana bar decreases with each cost |
| 6 | Wait for mana regeneration (if implemented) | Mana bar slowly increases |

**Full checklist:**
- [ ] All input keys trigger the correct abilities
- [ ] Health bar updates on damage and healing
- [ ] Mana bar updates on ability cost
- [ ] Cooldowns prevent ability spamming
- [ ] No errors or warnings in the Output Log
- [ ] UI is responsive (no noticeable delay between action and update)

---

## Phase 5: Advanced (Days 15+)

**Goal:** Expand your system with multiple ability sets, AI enemies, death/respawn, and the Character Data workflow.

### Multiple Ability Sets

Create distinct ability sets for different character classes or states.

| Ability Set | Example Abilities |
|-------------|-------------------|
| Warrior | Melee Attack, Shield Bash, War Cry |
| Mage | Fireball, Frost Nova, Teleport |
| Ranger | Arrow Shot, Trap, Evasive Roll |

**Implementation approach:**
1. Create separate `GameplayAbilitySet` assets for each class.
2. On character spawn or class selection, grant the appropriate set via the ASC.
3. Use tags to manage which set is active at any time.

**Dynamic ability set swapping:**
```
Event: OnClassChange
  -> Remove all abilities from ASC (or remove previous set)
  -> Grant new GameplayAbilitySet
  -> Update UI to show new available abilities
```

### AI Enemies

Add GAS-driven AI that uses abilities.

**AI setup:**

| Component | Configuration |
|-----------|---------------|
| Enemy Character | Has its own ASC with enemy-specific AbilitySet |
| AI Controller | Uses Behavior Tree with GAS task nodes |
| Enemy Abilities | Activated via AI logic rather than input |

**Key considerations:**
- Enemies need an ASC just like players.
- Enemy abilities do not need input tags -- they are activated by the AI controller.
- Enemy attributes (health, etc.) replicate the same way as player attributes.
- Enemy death should be handled through the same GameplayEffect/death flow as players.

**AI ability activation pattern:**
```
Behavior Tree Task
  -> Get distance to player
  -> If in range: Activate ability (via ASC->TryActivateAbility)
  -> Wait for cooldown (track via tags or a timer)
  -> Repeat
```

### Death and Respawn

Implement a death and respawn flow using GAS.

**Death flow:**

| Step | Action |
|------|--------|
| 1 | Health reaches 0 (from damage GameplayEffect) |
| 2 | `OnHealthChanged` delegate detects value <= 0 |
| 3 | Apply a "Death" GameplayEffect (Infinite duration) that grants a `Status.Dead` tag |
| 4 | `Status.Dead` tag blocks all ability activations (via `Activation Blocked Tags`) |
| 5 | Play death animation and disable character movement |
| 6 | Start respawn timer |

**Respawn flow:**

| Step | Action |
|------|--------|
| 1 | After respawn delay, remove the `Status.Dead` tag |
| 2 | Reset health to `MaxHealth` (via an Instant GameplayEffect) |
| 3 | Teleport character to respawn location |
| 4 | Re-enable input and movement |
| 5 | Notify UI to show respawn message |

### Character Data Workflow

Use data assets or data tables to define character stats and abilities externally.

**Data Asset approach:**

```
DataAsset: DA_CharacterStats_Warrior
  - Base Health: 150
  - Base Mana: 30
  - Attack Power: 15
  - Defense: 10
  - AbilitySet: GAS_Warrior
```

**Data Table approach:**

```csv
RowName,Health,MaxHealth,Mana,MaxMana,AttackPower,Defense
Warrior,150,150,30,30,15,10
Mage,80,80,100,100,8,5
Ranger,100,100,60,60,12,7
```

**Benefits of data-driven design:**
- Balance changes without code edits
- Designers can tweak values without touching Blueprints
- Easy to add new character classes
- Supports hot-reloading for rapid iteration

---

## Tips for Success

| Tip | Explanation |
|-----|-------------|
| **Start small** | Get one ability working perfectly before adding five more. |
| **Use PIE frequently** | Test in Play In Editor after every meaningful change. |
| **Name everything clearly** | Use consistent naming conventions (`GA_` for abilities, `GE_` for effects, `GC_` for cue notifiers, `AS_` for attribute sets). |
| **Read the logs** | The Output Log contains warnings and errors that point directly to problems. |
| **Use `ShowDebug AbilitySystem`** | This command is your best friend for understanding runtime GAS state. |
| **Follow the Myra conventions** | Myra follows Lyra-inspired patterns. Study the existing code and Blueprints before diverging. |
| **Build incrementally** | Each phase builds on the previous one. Do not skip ahead. |
| **Keep notes** | Document what works, what doesn't, and why. Your future self will thank you. |

---

## Common Beginner Mistakes to Avoid

| Mistake | Consequence | How to Avoid |
|---------|-------------|--------------|
| Creating abilities without a base class | Inconsistent behavior, missing replication | Always inherit from the Myra ability base class |
| Setting GameplayEffect duration to Instant for cooldowns | Cooldowns do not work | Cooldowns must be `Duration` effects |
| Forgetting to add the AbilitySet to the ASC | Abilities are never granted | Always assign the AbilitySet in the character or PlayerState |
| Using `NoRep` replication mode in multiplayer | Clients never receive attribute or ability updates | Use `Mixed` replication for multiplayer |
| Activating abilities directly on the server | Client input is ignored | Activate from the locally controlled pawn's ASC |
| Not setting default attribute values | Attributes show as 0 at game start | Apply an Infinite GameplayEffect at startup or set defaults in the AttributeSet |
| Confusing Input Tags with GameplayTags | Abilities do not bind to input | Input Tags are a specific subset of GameplayTags used by AbilitySets |
| Calling `EndAbility` too early | Ability tasks are cancelled prematurely | Only call `EndAbility` when all async tasks are complete |
| Not testing in multiplayer until late | Network bugs are harder to fix | Test in multiplayer as early as Phase 2 |
| Over-engineering the first ability | Analysis paralysis | Build the simplest version first, then iterate |

---

## When to Move to the Next Phase

Use the following criteria to determine readiness:

| Phase | Move On When You Can... |
|-------|------------------------|
| **Phase 1 -> Phase 2** | Explain what ASC, Ability, Effect, Tag, and AttributeSet are. Navigate the MyraStarter project without help. |
| **Phase 2 -> Phase 3** | Create a new ability, add it to an AbilitySet, bind it to input, and have it activate reliably in PIE. |
| **Phase 3 -> Phase 4** | Deal damage, heal, and see attribute values change correctly on both server and client. |
| **Phase 4 -> Phase 5** | Press a key, activate an ability, see health/mana change in the UI, and have cooldowns work. |
| **Phase 5 -> Confident** | Build a new character class with unique abilities, AI enemies that use GAS, and a working death/respawn flow. |

**Self-assessment:**

Before moving on, ask yourself:

- Can I explain how an ability activates from input to effect application?
- Can I create a new GameplayEffect and apply it through an ability?
- Can I read `ShowDebug AbilitySystem` output and understand what it shows?
- Do I know where to look in the [Troubleshooting guide](17-Troubleshooting.md) when something breaks?

If you answered **yes** to all of these, you are ready for the next phase. If not, review the current phase material and practice until you are confident.
