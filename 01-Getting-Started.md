# Getting Started

## Installation

1. Download the latest release from the [Releases page](https://github.com/archangel4031/Myra/releases), or clone the repository and use the `Plugins/Myra` folder.
2. Copy the `Plugins/Myra` folder into your project's `Plugins/` directory (create it if it doesn't exist).
3. Close the editor and Visual Studio.
4. Right-click your `.uproject` file → **Generate Visual Studio Project Files**.
5. Open Visual Studio and **Build** the project (Development Editor configuration).
6. Open the editor. The Myra plugin should appear enabled under **Edit → Plugins → Gameplay**.

> **Blueprint-only projects:** You must first add any C++ class to your project so Unreal creates the required build system files before you paste in the plugin folder.

---

## Enable Required Plugins

In **Edit → Plugins**, ensure these are enabled:

- Gameplay Abilities
- Enhanced Input

Myra's `.uplugin` declares these as dependencies, so they should be auto-enabled.

---

## Project Settings

Open **Edit → Project Settings → Plugins → Myra** and review:

| Setting | Recommended value |
|---|---|
| Default Replication Mode | `Mixed` (multiplayer) or `Full` (single-player) |
| Default To Player State ASC | `true` for multiplayer, `false` for single-player / AI |
| Default Attribute Init Effect | Your `GE_Init` Gameplay Effect class (optional global default) |
| Dead Tag | `Myra.State.Dead` |
| Ability Activating Tag | `Myra.State.AbilityActivating` |

See [Developer Settings](Developer-Settings) for a full description of every option.

**NOTE:** These setting are curently not working in the editor. They may be deprecated in the future, as the functionality is moved to Blueprints.



---

## Minimal Multiplayer Setup Checklist

**NOTE:** Support for multiplayer is limited for now. This plugin is not intended for multiplayer intensive games.

- [ ] Create a **Blueprint subclass** of `AMyraPlayerState`. Add your `UMyraAbilitySet` assets to **Default Ability Sets**.
- [ ] Create a **Blueprint subclass** of `AMyraCharacter`. Set **bUsePlayerStateASC = true** (default).
- [ ] In your **Game Mode**, set **Player State Class** to your `AMyraPlayerState` subclass.
- [ ] Create a `UMyraPawnData` data asset and assign it to the **Pawn Data** property on the `UMyraPawnExtensionComponent` found on your character.
- [ ] Create a `UMyraInputConfig` data asset and reference it from your `UMyraPawnData`.
- [ ] Create an **Instant Gameplay Effect** (`GE_Init`) that initialises attribute values (Override modifiers). Reference it from either `UMyraPawnData` or your `UMyraAbilitySet`.

---

## Minimal Single-Player / AI Setup Checklist

- [ ] Create a **Blueprint subclass** of `AMyraCharacter`.
- [ ] Set **bUsePlayerStateASC = false** on your character.
- [ ] Add `UMyraAbilitySet` assets to the character's **Default Ability Sets** array.
- [ ] Optionally set **Default Attribute Init Effect** on the character.
- [ ] YOu can also use `PawnData` to initialise abilities, attributes and input.

---

## Clean Rebuild

If you encounter compile errors after pulling updates, run the included PowerShell script:

```powershell
.\CleanUEBuild.ps1
```

This removes intermediate build artefacts and forces a full recompile.
