his is the part most users expect to be automatic, but in the current plugin it is manual.

### Step 7: Create Input Actions and Mapping Contexts

Create the usual Enhanced Input assets:

- input actions such as `IA_Ability1`, `IA_Ability2`
- a mapping context that binds keys or buttons to those actions

### Step 8: On each input event, activate by gameplay tag

In Blueprint, when an input action starts:

1. get the player's `UMyraAbilitySystemComponent`
2. call `Activate Ability By Tag`
3. pass the matching gameplay tag

Examples:

- `Input.Ability.Slot1`
- `Input.Ability.Slot2`
- `Input.Ability.Confirm`
- `Input.Ability.Cancel`

When the input action completes:

1. call `Release Ability By Tag`
2. pass the same gameplay tag

This is the tag matching chain:

```text
Input Action event
  -> Activate Ability By Tag(Input.Ability.Slot1)
      -> ASC TryActivateAbilitiesByTag(Input.Ability.Slot1)
          -> any granted ability spec with that tag can activate
```

Important:

- Myra does not convert input actions into gameplay tags automatically
- you must deliberately pass the same tag you stored in the ability set entry