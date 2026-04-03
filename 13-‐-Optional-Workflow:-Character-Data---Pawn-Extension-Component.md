Use this when you want a data-driven archetype asset that configures visuals and startup content together.

### What `CharacterData` contains

`UMyraCharacterData` can hold:

- `CharacterMesh`
- `AnimationBlueprint`
- `AbilitySets`
- `DefaultAttributeInitEffect`
- `WalkSpeed`
- `SprintSpeed`

Important current behavior:

- `WalkSpeed` is applied
- `SprintSpeed` exists in the asset but is not currently applied by the code

### Step 13: Create a `Myra Character Data` asset

1. Right-click in the Content Browser.
2. Choose `Miscellaneous -> Data Asset`.
3. Pick `Myra Character Data`.
4. Fill in the mesh, anim BP, ability sets, and init effect.

### Step 14: Add `MyraPawnExtensionComponent` to the character Blueprint

1. Open your character Blueprint.
2. Add `Myra Pawn Extension Component`.
3. Set its `CharacterData` reference to the asset you created.

### Step 15: Manually wire readiness events

This is the part you must not skip.

The component expects these functions to be called:

- `HandlePlayerStateReplicated()`
- `HandleAvatarSet()`
- `HandleControllerChanged()`

The current plugin code does not call them automatically from `AMyraCharacter`.

Practical Blueprint wiring idea:

1. after the player state becomes valid, call `HandlePlayerStateReplicated`
2. after the ASC has been initialized and avatar info is valid, call `HandleAvatarSet`
3. once the pawn is possessed or controlled, call `HandleControllerChanged`

Only after all three are true will the component:

- grant `CharacterData.AbilitySets` on the server
- apply `CharacterData.DefaultAttributeInitEffect` on the server
- swap mesh and animation class
- apply walk speed

### When to use this system

Use `CharacterData` if you want:

- one asset per hero/class/archetype
- mesh and GAS startup content kept together
- a higher-level config workflow

Avoid it if you want:

- the simplest possible setup
- all startup logic driven directly from the character and player state defaults