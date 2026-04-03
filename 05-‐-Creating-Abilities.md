### Step 5: Create a Gameplay Ability Blueprint

1. Create a Blueprint class derived from `UMyraGameplayAbility`.
2. Name it something like `GA_Fireball`, `GA_Dash`, or `GA_DefaultAttack`.
3. Open the ability Blueprint and configure the usual GAS fields:
   - ability tags
   - activation owned tags
   - block tags
   - cost gameplay effect
   - cooldown gameplay effect
4. Implement the ability logic in Blueprint using the normal GAS Blueprint events and tasks.

Useful Myra-specific fields:

- `ActivationPolicy`
  - `OnInputTriggered`: normal player input ability
  - `OnGranted`: passive ability that auto-activates when granted
  - `OnSpawn`: auto-activates when avatar setup happens

Useful Myra-specific helper functions:

- `GetMyraCharacter()`
- `GetMyraAbilitySystemComponent()`
- `GetAbilityCostAmount()`
- `GetAbilityCooldownDuration()`
- `GetAbilityCooldownTimeRemaining()`

### Cost and cooldown setup

Costs and cooldowns still use standard GAS gameplay effects.

Typical pattern:

1. Create a cost Gameplay Effect that subtracts mana or stamina.
2. Create a cooldown Gameplay Effect with a duration and cooldown tags.
3. Assign them in the ability Blueprint.

Myra's helpers simply make those values easier to read for UI.