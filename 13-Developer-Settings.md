# Developer Settings

Myra exposes plugin-wide configuration under **Edit → Project Settings → Plugins → Myra**. Settings are stored in `DefaultGame.ini` and read at runtime via `UMyraDeveloperSettings::Get()`.

---

## Settings Reference

### Replication

| Property | Default | Description |
|---|---|---|
| `DefaultReplicationMode` | `Mixed` | ASC replication mode applied to all new Myra pawn avatars. `Full` replicates all GE info to every client (use for single-player). `Mixed` replicates GEs to the owning client only; tags and predictions go to all (best for most multiplayer games). `Minimal` replicates tags only (use for AI or actors where clients do not need GE details). |

> **Note:** Prior to beta-4 this was hardcoded to `Mixed`. It is now configurable here.

### Architecture

| Property | Default | Description |
|---|---|---|
| `bDefaultToPlayerStateASC` | `true` | Controls the default value of `bUsePlayerStateASC` on `UMyraPawnAbilityComponent`. Recommended `true` for multiplayer, `false` for single-player or AI-only projects. |

### Attributes

| Property | Default | Description |
|---|---|---|
| `DefaultAttributeInitEffect` | null | A soft class path to the default attribute initialization GE. Acts as a project-wide fallback. Individual pawns can override this via their own `PawnData` or `UMyraPawnAbilityComponent::DefaultAttributeInitEffect`. |

### Tags

| Property | Default | Description |
|---|---|---|
| `DeadTag` | `State.Dead` | Gameplay tag applied to the ASC when Health reaches zero. Used to block ability activation and trigger death callbacks. Must match a tag registered in your project's GameplayTagsList.ini or as a native tag. |
| `AbilityActivatingTag` | `State.AbilityActivating` | Gameplay tag applied while any ability is actively running. Useful for driving animation blend states. |

---

## Accessing Settings in C++

```cpp
#include "MyraDeveloperSettings.h"

const UMyraDeveloperSettings* Settings = UMyraDeveloperSettings::Get();
EGameplayEffectReplicationMode Mode = Settings->DefaultReplicationMode;
FGameplayTag DeadTag = Settings->DeadTag;
```

---

## Notes

- `DeadTag` and `AbilityActivatingTag` default values are set in `UMyraDeveloperSettings::UMyraDeveloperSettings()` using `FGameplayTag::RequestGameplayTag` with `false` (no error if missing). Make sure the matching tags exist in your project before shipping.
- Settings are marked `Config = Game`, so they go in `DefaultGame.ini` and can be overridden per-platform with the standard Unreal config hierarchy.