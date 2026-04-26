# Attribute Set Generator

Myra includes an editor wizard that reads a `UMyraAttributeDefinition` data asset and generates a complete, replication-ready C++ `UMyraBaseAttributeSet` subclass — without you having to write any boilerplate.

---

## Overview

The generator produces two files:

| File | Location |
|---|---|
| `Myra<Name>AttributeSet.h` | `Plugins/Myra/Source/Myra/Public/AbilitySystem/CustomAttributeSets/` |
| `Myra<Name>AttributeSet.cpp` | `Plugins/Myra/Source/Myra/Private/AbilitySystem/CustomAttributeSets/` |

> **The generator only creates NEW files.** It will never modify any existing file unless you enable the **Overwrite Existing** checkbox.

> New Attribute Set C++ files are created in the Plugin Directory under `Plugins/Myra/Source/Myra/Public/AbilitySystem/CustomAttributeSets/`.
---

## Step 1 — Create a UMyraAttributeDefinition Asset

1. In the Content Browser, right-click → **Myra → Attribute Definition**.
2. Name the asset descriptively (e.g. `Myra_RPGAttributeDefinition`).
3. Open the asset and fill in the fields:

### Asset Properties

| Property | Description |
|---|---|
| `AttributeSetName` | Class name suffix. `"Combat"` generates `UMyraCombatAttributeSet`. |
| `Attributes` | Array of attribute entries (see below). |
| `bGenerateDamageHealingLogic` | If `true`, the generated `.cpp` includes `PostGameplayEffectExecute` logic that handles Damage and Healing meta attributes (if those are present in the Attributes array). |
| `ExtraIncludes` | Additional `#include` lines added to the generated header. Use if your attributes depend on project-specific classes. |

### Attribute Entry Fields (`FMyraAttributeDefinitionEntry`)

| Field | Type | Description |
|---|---|---|
| `AttributeName` | `FName` | Name of the attribute. Must be alphanumeric, no spaces. E.g. `Strength`, `AttackSpeed`. |
| `DefaultValue` | `float` | Default value before any Gameplay Effects are applied. |
| `bCreateMaxAttribute` | `bool` | If `true`, a paired `Max<Name>` attribute is generated automatically and used to clamp the base attribute in `PreAttributeChange`. |
| `MaxDefaultValue` | `float` | Default value for the auto-generated Max attribute (only shown when `bCreateMaxAttribute = true`). |
| `bReplicated` | `bool` | Whether this attribute replicates to clients. Set `false` for server-only simulation values. |
| `bIsMetaAttribute` | `bool` | When `true`, the attribute is transient, never replicated, and zeroed after `PostGameplayEffectExecute`. Use for Damage, Healing, or any intermediary value. Forces `bReplicated = false` and `bCreateMaxAttribute = false`. |
| `Tooltip` | `FText` | Editor tooltip shown for this attribute in the Details panel of the generated asset. |

---

## Step 2 — Open the Wizard

In the Unreal Editor menu bar, go to **Tools → Myra Attribute Set Wizard**.

---

## Step 3 — Generate

1. In the wizard, use the asset picker to select your `UMyraAttributeDefinition` asset.
2. Optionally check **Overwrite Existing** if you want to regenerate a file that already exists.
3. Click **Generate**.
4. The result log at the bottom of the wizard shows the generated file paths and any errors or warnings.
5. After a successful generation, a dialog appears with next-step instructions.

---

## Step 4 — Compile

_It is recommended to do a full recompile at this stage. Run the included PowerShell script `.\CleanUEBuild.ps1` to remove intermediate build artefacts and force a full recompile. After running the script, Right-click your `.uproject` file → **Generate Visual Studio Project Files**._

Close the editor and build the project in Visual Studio (or use **Tools → Compile** inside the editor if your project supports live coding). After compiling, the new attribute set class is available.

---

## Step 5 — Add to an Ability Set

Add your new `UMyra<Name>AttributeSet` class to a `UMyraAbilitySet` asset's **Granted Attribute Sets** array. When that set is granted to an ASC, an instance of your new set is created automatically.

---

## What the Generator Produces

For a definition named `RPGSet` with attributes `Strength` (max, replicated) and `Mana` (max, replicated):

**Generated header includes:**
- `ATTRIBUTE_ACCESSORS` macro calls for `Strength`, `MaxStrength`, `Mana`, `MaxMana`
- `UPROPERTY` declarations with `ReplicatedUsing = OnRep_<Name>`
- `OnRep_` function declarations

**Generated source includes:**
- `GetLifetimeReplicatedProps` with `DOREPLIFETIME_CONDITION_NOTIFY` for each replicated attribute
- `PreAttributeChange` with clamping logic (using Max attributes)
- `PostGameplayEffectExecute` with optional Damage/Healing meta handling
- `OnRep_` implementations using `GAMEPLAYATTRIBUTE_REPNOTIFY`

---

## Data Validation

The definition asset validates attribute names when saved in the editor. Names that are empty, non-alphanumeric, or begin with a number will be flagged as errors in the Data Validation result, and the wizard will refuse to generate from an invalid asset.
