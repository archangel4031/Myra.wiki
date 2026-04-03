If you want the least complicated path to getting something working:

1. make a `BP_MyraPlayerState` from `AMyraPlayerState`
2. make a `BP_MyraCharacter` from `AMyraCharacter`
3. set the GameMode to use them
4. create one init Gameplay Effect for starting stats
5. create one ability Blueprint from `UMyraGameplayAbility`
6. create one `Myra Ability Set` data asset
7. put the ability in the set and give it `Input.Ability.Slot1`
8. assign the ability set to the player state's `Default Ability Sets`
9. bind an input action in Blueprint and call `Activate Ability By Tag(Input.Ability.Slot1)`

That gives you a clean first end-to-end test of the plugin.