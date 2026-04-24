# 03 - Important Current Behavior You Should Know Up Front

Due to Myra's alpha state, there are several important behaviors and limitations you should be aware of before using the plugin.

---

## ⚠️ Critical Known Behaviors

### 1. Attribute Set Generation

- Custom attribute sets are **still native C++ classes**
- The Myra wizard **generates the C++ code for you**, but you **must compile** the project after generation
- Changes to attribute definitions require a **full recompile** to take effect

### 2. Attribute Naming

The plugin has **basic error checking** for attribute names:

✅ **Valid names**: `Health`, `MaxMana`, `Stamina2`, `AttackPower`  
❌ **Invalid names**: `health` (lowercase may cause issues), `Max Health` (contains space), `1stAttribute` (starts with number)

> **Rule**: Use only **alphabets and numbers without spaces**. Names may **not begin with a number**. The plugin will ignore invalid attribute names.

### 3. Replication Mode

- Default replication mode is set to **Mixed** (recommended for multiplayer)
- For **single-player games**, you can use **Full** replication mode
- The replication mode affects how attributes and abilities synchronize across the network

---

## Gameplay Tags

### Tag Hierarchy

All native Myra tags start with `Myra.*`

Example tag structure:
```
Myra.
├── Ability.
│   ├── Fireball
│   └── Dash
├── Cooldown.
├── Cost.
└── Status.
    └── Dead
```

> **Important**: Do not modify the native tag hierarchy manually. Use the plugin's tag management system. Or add your own Tags as needed.

---

## Attribute Set Behavior

### Base Attribute Set

The included `MyraAttributeSet` contains:

| Attribute | Purpose | Notes |
|-----------|---------|-------|
| `Health` | Current HP | Clamped against MaxHealth |
| `MaxHealth` | Maximum HP | Derived attribute |
| `Mana` | Current MP | Clamped against MaxMana |
| `MaxMana` | Maximum MP | Derived attribute |
| `Stamina` | Current SP | Clamped against MaxStamina |
| `MaxStamina` | Maximum SP | Derived attribute |
| `Damage` | Meta-attribute | Used for damage calculations, not read directly |
| `Healing` | Meta-attribute | Used for healing calculations, not read directly |

### Meta-Attributes Explained

`Damage` and `Healing` are **meta-attributes**:

1. Effects apply to these attributes
2. The ASC converts them into **Health changes** via execution calculations
3. You typically **do not read these directly in UI**
4. They exist to facilitate the damage/healing pipeline

---

## Ability Activation Policies

MyraGameplayAbility supports different activation policies:

| Policy | Behavior |
|--------|----------|
| `OnInputTriggered` | Activates when input is pressed |
| `OnInputHeld` | Activates while input is held |
| `OnInputReleased` | Activates when input is released |
| `Manual` | Requires manual activation via code |

> **Note**: Input binding requires proper setup in both the AbilitySet and your project's input mappings.

---

## Known Issues

### For All Users

| Issue | Workaround |
|-------|------------|
| Ability Set doesn't grant abilities | Ensure ASC is initialized before granting |
| Attribute values show as 0 | Verify AttributeSet is properly spawned |
| Cooldowns don't trigger | Check Gameplay Tags are configured correctly |

### For Mac Users Only

You will need to manually add `NetCore` to `PublicDependencyModuleNames` array in **YourProject.Build.cs** file.

Refer to [this issue](https://github.com/archangel4031/Myra/issues/1) for more information.

---

## Breaking Changes to Expect

Since Myra is in alpha, be prepared for:

- 🔄 Class name changes
- 🔄 API modifications
- 🔄 Data asset structure changes
- 🔄 Tag hierarchy updates

> **Advice**: Keep your project modular so you can adapt to changes more easily.

---

## Reporting Issues

When reporting bugs, include:

1. **UE Version**: 5.7
2. **Myra Version**: Alpha
3. **Steps to reproduce**
4. **Expected vs actual behavior**
5. **Screenshots/videos** if applicable

[Report on GitHub](https://github.com/archangel4031/Myra/issues)

---

## Next Steps

- 📖 Understand the [Core Concepts](04-Core-Concepts)
- 🛠️ Set up [Multiplayer PlayerState ASC](05-Recommended-Setup-Multiplayer-PlayerState)
- 🚀 Follow the [Quick Start Guide](Quick-Start)
