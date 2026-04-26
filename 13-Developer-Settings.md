# Developer Settings

**WARNING:** Developer Setting are not fully integrated and may be deprecated in the future.

`UMyraDeveloperSettings` provides plugin-wide configuration options accessible under **Edit → Project Settings → Plugins → Myra**.

Settings are stored in `DefaultGame.ini` and are available at runtime via:

```cpp
const UMyraDeveloperSettings* Settings = UMyraDeveloperSettings::Get();
```

---

## Replication

| Setting | Type | Default | Description |
|---|---|---|---|
| `DefaultReplicationMode` | `EGameplayEffectReplicationMode` | `Mixed` | Default ASC replication mode applied to new characters. **Full** — all GE info replicated to every client (single-player). **Mixed** — GEs replicated to owner only; tags and predictions replicated to all (recommended for most multiplayer games). **Minimal** — only tags replicated (AI or characters where clients don't need GE details). |

---

## Architecture

| Setting | Type | Default | Description |
|---|---|---|---|
| `bDefaultToPlayerStateASC` | `bool` | `true` | When `true`, new `AMyraCharacter` subclasses default to using the PlayerState ASC. Disable for single-player or AI-only projects. |

---

## Attributes

| Setting | Type | Description |
|---|---|---|
| `DefaultAttributeInitEffect` | `FSoftClassPath` | Global default Gameplay Effect class used to initialize attributes. Individual characters or PawnData assets can override this with their own. |

---

## Tags

| Setting | Type | Description |
|---|---|---|
| `DeadTag` | `FGameplayTag` | Tag applied to the ASC when a character is dead. Used by `UMyraGameplayAbility::CanActivateAbility` to block all abilities. Default: `Myra.State.Dead`. |
| `AbilityActivatingTag` | `FGameplayTag` | Tag applied while any ability is actively executing. Default: `Myra.State.AbilityActivating`. |

---

## Notes

- Changes to these settings take effect after restarting the editor or reloading the project settings.
- Tags configured here are also available at runtime through `UMyraDeveloperSettings::Get()->DeadTag` etc., so you can reference them in C++ without hardcoding tag strings.
