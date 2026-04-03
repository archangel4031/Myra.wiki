### My abilities are not activating

Check:

1. was the ability actually granted through an ability set?
2. did the grant happen on the server?
3. does the input event call `Activate Ability By Tag` with the same tag used in the ability set?
4. can the ability activate according to its normal GAS rules?
5. is the character using the correct ASC path?

### My character has no attributes

Check:

1. are you reading from the correct ASC?
2. are you using the built-in base attribute set or did you forget to grant your custom one?
3. did you compile after generating a new attribute set?

### My generated attribute set class does not appear in the editor

Check:

1. did the wizard finish successfully?
2. did you compile the project afterward?
3. did Unreal reload the module after compile?

### Health reaches zero but my death event does not fire

This is the current code behavior unless you also add `State.Dead`.

Remember:

- `GameEvent.Death` is sent automatically
- `State.Dead` is not added automatically by the base attribute set

### My `CharacterData` is not being applied

Check:

1. did you add `MyraPawnExtensionComponent` to the character?
2. did you assign the `CharacterData` asset on that component?
3. did you manually call:
   - `HandlePlayerStateReplicated`
   - `HandleAvatarSet`
   - `HandleControllerChanged`

Until all required readiness flags are set, the component will not apply the data.