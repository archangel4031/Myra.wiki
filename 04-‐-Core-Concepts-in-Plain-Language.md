### `UMyraAbilitySystemComponent`

This is the ASC you will work with.

Use it to:

- grant an ability set
- remove an ability set
- apply an effect to self
- read attribute values
- listen for attribute changes

### `UMyraAttributeSet`

This is the default stat class already included by the plugin.

It contains:

- `Health`
- `MaxHealth`
- `Mana`
- `MaxMana`
- `Stamina`
- `MaxStamina`
- `Damage`
- `Healing`

`Damage` and `Healing` are meta attributes. That means:

- effects apply to `Damage` or `Healing`
- the attribute set converts them into health changes
- you usually do not read them directly in UI

### `UMyraGameplayAbility`

This is the class your ability Blueprints should derive from.

It adds:

- activation policy
- convenience functions for character/ASC access
- cost and cooldown query helpers

### `UMyraAbilitySet`

This is the main user-facing runtime asset.

An ability set can contain:

- ability classes to grant
- extra attribute set classes to spawn on the ASC
- gameplay effects to apply immediately on grant

This is the easiest way to give a character a package of GAS content.

### `UMyraCharacterData`

This is optional.

Use it if you want one asset to describe:

- mesh
- animation blueprint
- startup ability sets
- startup attribute effect
- movement speed

This asset is applied by `UMyraPawnExtensionComponent`.

### `UMyraAttributeDefinition`

This is an editor-only authoring asset.

Use it to define a custom attribute set, then run the wizard to generate the C++ class.