# Final Advice

This page collects tips, best practices, and hard-won lessons for working with the MyraStarter project and the Gameplay Ability System in UE5. Read it after you have completed the beginner workflow, or return to it whenever you need a refresher.

---

## Table of Contents

- [Keep It Simple](#keep-it-simple)
- [Test Frequently](#test-frequently)
- [Follow the Patterns](#follow-the-patterns)
- [Document Your Work](#document-your-work)
- [Back Up Your Project](#back-up-your-project)
- [Contribute to the Community](#contribute-to-the-community)
- [Stay Updated](#stay-updated)
- [When Things Break](#when-things-break)
- [Final Words](#final-words)

---

## Keep It Simple

The most common mistake GAS beginners make is over-engineering their system before they understand the basics. Resist this urge.

### Start with Minimal Setup

Your first ability should do **one thing** and do it well.

| Do This | Not This |
|---------|----------|
| A fireball that deals 20 damage and applies a GameplayEffect | A fireball that scales with three attributes, applies burning, slows, triggers combos, spawns three VFX variants, plays conditional audio, and updates six UI widgets |
| An Instant damage effect | A custom execution calculation that queries five attributes, applies resistances, checks for immunities, factors in distance, and calculates critical hits |
| A single AbilitySet with three abilities | Five AbilitySets, each with ten abilities, dynamically swapped based on stance, class, and equipment |

### Add Complexity Gradually

Once a basic ability works, expand it incrementally:

```
Iteration 1: Fireball deals fixed damage
Iteration 2: Damage scales with AttackPower attribute
Iteration 3: Add mana cost
Iteration 4: Add cooldown
Iteration 5: Add burning GameplayEffect (Duration) on hit
Iteration 6: Add VFX and audio cues
Iteration 7: Add client-side prediction
```

Each iteration should be tested and verified before moving to the next. If something breaks, you know exactly which change caused it.

### Don't Over-Engineer Early

Questions to ask before adding complexity:

| Question | If the answer is "No"... |
|----------|-------------------------|
| Does my basic ability work? | Fix it before adding features |
| Do I actually need this feature for my game? | Skip it for now |
| Can I add this feature later without rewriting everything? | If yes, defer it |
| Do I understand how the feature interacts with GAS? | Study it first, implement later |

**Rule of thumb:** If you cannot explain how your ability works on a whiteboard in two minutes, it is too complex for your first pass.

---

## Test Frequently

Testing is not optional. It is the fastest way to find and fix problems.

### Test After Each Change

| Change | Test Immediately |
|--------|-----------------|
| Modified a GameplayEffect | Apply it in PIE and verify the attribute change |
| Added a new ability | Activate it and trace its execution |
| Changed an attribute default value | Check the value at game start |
| Updated an input binding | Press the key and confirm activation |
| Modified replication settings | Test in multiplayer (listen server) |

### Use PIE (Play In Editor) Often

PIE is your primary testing environment. Make heavy use of it.

**PIE best practices:**

| Practice | Why |
|----------|-----|
| Test in Single Player first | Faster iteration, easier to isolate issues |
| Test in Listen Server second | Catches replication issues early |
| Test in Dedicated Server (if applicable) | Final network validation before deployment |
| Use the console (`~`) frequently | Access debug commands, cheats, and console variables |
| Save test maps | Keep a dedicated test map with dummies, triggers, and debug UI |

**Recommended test map setup:**

```
Test Map: MAP_DebugArena
  - Flat plane with grid
  - Player start
  - 2-3 enemy dummies (static, with visible health bars)
  - Debug UI widget (always visible, showing all attributes)
  - Cheat commands bound to keys (e.g., "K" = kill self, "H" = full heal)
```

### Test in Multiplayer Early

Do not wait until your entire single-player game is finished to test networking. Test in multiplayer as soon as your first ability works in single-player.

**Multiplayer testing checklist:**

- [ ] Start a listen server (Players: 2)
- [ ] Verify server player abilities work
- [ ] Verify client player abilities work
- [ ] Damage from server player appears on client
- [ ] Damage from client player appears on server
- [ ] Health/mana UI updates correctly on both machines
- [ ] Cooldowns are synchronized
- [ ] No `ShowDebug AbilitySystem` discrepancies between server and client

---

## Follow the Patterns

MyraStarter follows patterns inspired by Epic's **Lyra** starter game. These patterns exist for good reasons -- they are battle-tested and align with how GAS is designed to work.

### Use Lyra-Inspired Patterns

Key patterns you will find in MyraStarter:

| Pattern | Description | Where to Find It |
|---------|-------------|------------------|
| **AbilitySet-based granting** | Abilities are granted via `GameplayAbilitySet` assets, not individually | Character blueprint or `MyraAbilitySystemComponent` |
| **Data-driven configuration** | Stats, abilities, and effects are defined in Data Assets or Data Tables | `Content/Data/` folder |
| **Tag-driven state management** | GameplayTags control ability activation blocking, cancellation, and state | All abilities and effects |
| **ASC on PlayerState or Character** | The AbilitySystemComponent lives on the appropriate owner based on game type | Character or PlayerState class |
| **AttributeSet separation** | Attributes are defined in a dedicated `AttributeSet` class, not on the character | `MyraAttributeSet` |
| **Execution Calculations for damage** | Damage is calculated via a `GameplayEffectExecutionCalculation`, not hardcoded in effects | `GEExec_Damage` or similar |

### Don't Fight the Framework

GAS has specific ways of doing things. Working against these patterns will cause pain.

| Instead of This... | Do This |
|--------------------|---------|
| Manually calling health setters | Apply a GameplayEffect that modifies health |
| Checking `if (Health < 0)` for death | Use a GameplayEffect that grants a `Status.Dead` tag when health is depleted |
| Spawning VFX directly in the ability | Use a `GameplayCue` (GC_) for networked VFX and audio |
| Managing cooldowns with timers | Use a cooldown GameplayEffect and the ability's built-in cooldown system |
| Rolling custom input handling | Use Enhanced Input with GAS input tags and AbilitySets |
| Storing ability state in custom variables | Use GameplayTags and the ability's built-in state management |

### Learn Why Things Are Done This Way

Before changing a pattern, understand why it exists.

**Example: Why use GameplayCues instead of spawning VFX directly?**

| Reason | Explanation |
|--------|-------------|
| Replication | GameplayCues automatically replicate to all relevant clients |
| Decoupling | VFX/audio are defined separately from ability logic, allowing designers to iterate without touching code |
| Performance | Cues can be pooled, batched, and managed by the system |
| Consistency | All visual/audio feedback follows the same pipeline |

**Study approach:**
1. Look at an existing ability in MyraStarter.
2. Trace every node and connection.
3. Ask "why" for each decision.
4. Research the GAS documentation for that pattern.
5. Only then decide if you need to change it.

---

## Document Your Work

Good documentation saves hours of confusion later.

### Comment Your Blueprints

Every non-trivial Blueprint should have comments.

| Where to Comment | What to Write |
|------------------|---------------|
| First node in an ability | "Activates on input. Applies GE_Damage to target. Spawns GC_Fireball." |
| Branch nodes | "Check if target has Status.Dead -- if so, skip damage" |
| Complex calculations | "Damage = AttackPower * 1.5 - Defense * 0.3" |
| Event dispatchers | "Fired when ability completes. Used by UI to reset cooldown indicator." |

**Blueprint commenting tips:**
- Use **Comment Boxes** (C key) to group related nodes
- Use **color coding** for different execution paths
- Add **notes** on nodes that have non-obvious settings
- Keep the graph **clean** -- remove unused wires and nodes

### Name Nodes Clearly

Default node names like `CallFunc_...` are unreadable. Rename them.

| Bad Name | Good Name |
|----------|-----------|
| `CallFunc_MakeVector_ReturnValue` | `DashDirection` |
| `K2Node_IfThenElse_0` | `HasEnoughMana?` |
| `CallFunc_SetRelativeScale3D_0` | `Set VFX Scale` |
| `GameplayTask_WaitDelay_0` | `Wait for Cooldown` |

**How to rename nodes:**
1. Select the node
2. Press `F2` or right-click > Rename
3. Enter a descriptive name

### Keep a Dev Log

Maintain a simple text or Markdown file with your development notes.

**Example dev log entry:**

```markdown
## 2025-04-10 -- Fireball Ability

### What I built:
- GA_Fireball: Projectile ability with damage and VFX
- GE_FireballDamage: Instant effect, -25 Health
- GE_FireballCooldown: Duration effect, 3s cooldown
- GC_FireballImpact: VFX and audio on hit

### What worked:
- Damage applies correctly on server
- VFX replicates to clients

### What didn't work:
- Client could not activate initially -- input tag was missing from AbilitySet
- VFX was spawning twice -- fixed by moving spawn to a GameplayCue

### Next steps:
- Add mana cost
- Add burning effect (DoT) on hit
- Test in dedicated server
```

---

## Back Up Your Project

Data loss is not a matter of *if* but *when*. Protect yourself.

### Use Version Control (Git)

Git is the standard for game development projects.

**Recommended setup:**

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **Git LFS** | Large file storage (for .uasset files) |
| **.gitignore** | Exclude Intermediate/, Saved/, DerivedDataCache/ |
| **GitHub / GitLab** | Remote hosting and collaboration |

**Essential .gitignore entries for UE5:**

```
# UE5 generated folders
Intermediate/
Saved/
DerivedDataCache/
Binaries/

# IDE files
.vs/
.vscode/
*.suo
*.user

# OS files
.DS_Store
Thumbs.db
```

**Commit frequently:**

| When to Commit | Example Message |
|----------------|-----------------|
| After a working ability is complete | `feat: add fireball ability with damage and cooldown` |
| After fixing a bug | `fix: resolve ability activation on client` |
| After refactoring | `refactor: restructure ability granting system` |
| Before a risky change | `chore: snapshot before damage calculation rework` |

### Make Backups Before Major Changes

Before any significant refactoring:

1. **Commit your current work** to Git.
2. **Create a tagged snapshot**: `git tag -a v0.1.0 -m "Snapshot before damage rework"`
3. **Create a copy** of the project folder (optional but recommended for very risky changes).
4. Proceed with the change.

**Backup checklist before major work:**
- [ ] All changes committed
- [ ] Git tag created
- [ ] Optional: full project folder copy with timestamp
- [ ] Dev log updated with current state

### Know How to Roll Back

If something goes wrong:

```bash
# Revert the last commit
git reset --hard HEAD~1

# Switch to a previous tag
git checkout v0.1.0

# Discard uncommitted changes
git checkout -- .
git clean -fd
```

**Important:** Always test the rolled-back version by regenerating project files and compiling.

---

## Contribute to the Community

MyraStarter is an open-source project. Your contributions help everyone.

### Report Bugs

When you find a bug in MyraStarter:

1. **Verify it is reproducible.** Test it at least twice.
2. **Gather information.** UE5 version, commit hash, steps to reproduce, logs.
3. **Check existing issues.** Someone may have already reported it.
4. **Open a GitHub issue.** Use the bug report template and provide all details.

### Share Your Learnings

If you discovered something non-obvious, share it.

| Where | What |
|-------|------|
| **Discord** | Quick tips, questions, and discussions |
| **GitHub Discussions** | Longer-form tutorials and walkthroughs |
| **YouTube / Blog** | In-depth guides with video or screenshots |
| **UE Forums** | General GAS knowledge sharing |

### Help Others

The best way to solidify your own understanding is to teach.

- Answer questions on Discord
- Review pull requests
- Improve documentation
- Share your Blueprint setups

---

## Stay Updated

MyraStarter and GAS are evolving. Stay current.

### Watch the Myra Repository

On GitHub:
1. Navigate to the MyraStarter repository
2. Click **Watch** > **All Activity** or **Custom** (for releases only)
3. You will receive notifications for new releases, issues, and discussions

### Join the Discord

The Discord server is the primary communication hub for the community.

| Channels to follow | Purpose |
|--------------------|---------|
| `#announcements` | Project updates and releases |
| `#help` | Ask questions and get assistance |
| `#showcase` | Share what you have built |
| `#resources` | Links to tutorials, tools, and documentation |

### Read the Changelog Before Updating

Before pulling the latest changes:

1. **Read the CHANGELOG or release notes.** Understand what has changed.
2. **Back up your project.** See [Back Up Your Project](#back-up-your-project).
3. **Test in a copy first.** Pull changes into a test copy of your project, not your primary working copy.
4. **Check for breaking changes.** Major updates may require Blueprint or code migration.

**Update checklist:**

- [ ] Read changelog
- [ ] Back up current project
- [ ] Pull changes into a test copy
- [ ] Compile and test in PIE
- [ ] Verify all custom abilities and effects still work
- [ ] If everything works, apply to primary project
- [ ] If something breaks, roll back and investigate

---

## When Things Break

Things will break. It is inevitable. Here is how to handle it.

### Don't Panic

Every broken project is fixable. The question is how long it takes.

| Mindset | Approach |
|---------|----------|
| "Everything is broken!" | Step away for 10 minutes. Come back with fresh eyes. |
| "I don't know what changed." | Check your Git log. Compare with the last known-good commit. |
| "This worked yesterday." | Identify what changed between yesterday and today. |

### Check Recent Changes

The most likely cause of a break is the most recent change.

**Investigation steps:**

| Step | Action |
|------|--------|
| 1 | Open the Output Log. Look for errors or warnings. |
| 2 | Check the last Blueprints you edited. Did you disconnect a wire? Change a variable type? |
| 3 | Check the last C++ files you modified. Did you change a function signature? Remove a property? |
| 4 | Run `git diff` to see exactly what changed. |
| 5 | Revert the most recent change and test again. |

### Compare with Working Examples

MyraStarter includes working examples of abilities, effects, and systems. When something you built does not work:

1. **Find the closest working example** in the project.
2. **Compare side-by-side.** Open both Blueprints or source files.
3. **Identify differences.** Look for missing nodes, different settings, or disconnected wires.
4. **Copy the working pattern.** Adapt your setup to match the working example.

**Common comparison points:**

| Area | What to Compare |
|------|-----------------|
| Ability | Activation flow, task nodes, EndAbility call, replication settings |
| GameplayEffect | Duration type, modifiers, tags, stacking settings |
| AttributeSet | Attribute definitions, replication macros, default values |
| Input | Input tag names, Input Action mappings, Input Mapping Context assignment |

### Ask for Help

If you cannot fix it yourself after a reasonable effort:

1. **Prepare your information.** See [What Information to Include](17-Troubleshooting.md#what-information-to-include) in the Troubleshooting guide.
2. **Post in the right place.** Discord `#help` for quick questions, GitHub Issues for bugs.
3. **Be specific.** "It doesn't work" gets no useful responses. "Ability GA_Fireball does not activate when I press Q, but ShowDebug shows it is granted" gets answers.
4. **Be patient.** Community members help in their free time.

---

## Final Words

GAS is a powerful system, but it has a steep learning curve. MyraStarter exists to flatten that curve and give you a head start. Here are some parting thoughts:

| Principle | Takeaway |
|-----------|----------|
| **Patience** | GAS takes time to internalize. Expect confusion. Expect breakthroughs. Both are normal. |
| **Curiosity** | Open every Blueprint. Read every source file. Ask why. The answers are in the project. |
| **Iteration** | Your first implementation will not be your last. That is fine. Build, test, refine. |
| **Community** | You are not alone. The Myra community is here to help. Use it. |
| **Fun** | You are building a game. Enjoy the process. Celebrate small wins -- a working ability is an achievement. |

**Your next steps:**

1. If you are just starting, go to the [Suggested Beginner Workflow](18-Suggested-Beginner-Workflow.md).
2. If you are stuck, check the [Troubleshooting guide](17-Troubleshooting.md).
3. If you want to dive deeper, explore the code in `Source/` and the Blueprints in `Content/`.
4. If you want to contribute, join the Discord and look at open issues on GitHub.

Good luck, and may your abilities always activate on the first try.
