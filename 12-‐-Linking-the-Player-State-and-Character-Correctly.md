This is one of the most important parts of using the plugin.

### What the code does automatically

If your character uses the player-state ASC path:

- server: `PossessedBy()` calls `InitAbilitySystemForPlayerState()`
- client: `OnRep_PlayerState()` calls `InitAbilitySystemForPlayerState()`

That function:

1. gets the `AMyraPlayerState`
2. gets its `UMyraAbilitySystemComponent`
3. stores it in the character
4. calls `InitAbilityActorInfo(PlayerState, Character)`

This is the actual GAS link between owner and avatar.

### What you must do in project setup

You must make sure:

1. your GameMode really uses the Myra PlayerState class
2. your character really inherits from `AMyraCharacter`
3. `bUsePlayerStateASC` is left enabled

If any of those are wrong, the character will not find the expected ASC.