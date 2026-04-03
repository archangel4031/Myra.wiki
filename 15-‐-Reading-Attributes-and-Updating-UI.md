There are two good event sources.

### Option A: Listen on the ASC

`UMyraAbilitySystemComponent` exposes:

- `OnAttributeChanged`

This gives:

- the attribute that changed
- old value
- new value

Good for:

- generic UI systems
- one widget handling multiple stats

### Option B: Listen on the character

`AMyraCharacter` exposes:

- `OnHealthChanged`
- `OnDeathEvent`

Good for:

- health bars
- hit flash logic
- death reactions

Important current limitation:

- `OnDeathEvent` depends on `State.Dead` being added
- health reaching `0` alone does not currently add that tag in the base plugin