The built-in `UMyraAttributeSet` expects damage and healing to go through meta attributes.

### Damage effect

Create a Gameplay Effect Blueprint:

1. set `Duration Policy` to `Instant`
2. add a modifier for `Damage`
3. use an additive value such as `20`

What happens:

- the effect adds to `Damage`
- `UMyraAttributeSet::PostGameplayEffectExecute()` reads `Damage`
- it subtracts that amount from `Health`
- then it resets `Damage` back to `0`

### Healing effect

Create another Gameplay Effect Blueprint:

1. set `Duration Policy` to `Instant`
2. add a modifier for `Healing`
3. use an additive value such as `15`

What happens:

- the effect adds to `Healing`
- the attribute set adds that amount to `Health`
- then it resets `Healing` back to `0`

### Health clamping

Myra automatically clamps:

- `Health` between `0` and `MaxHealth`
- `Mana` between `0` and `MaxMana`
- `Stamina` between `0` and `MaxStamina`