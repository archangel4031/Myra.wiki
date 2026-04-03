If you do not want the ASC on the player state:

### Step 16: Use the owned ASC path

1. Create a Blueprint derived from `AMyraCharacter`
2. disable `bUsePlayerStateASC`
3. put your ability sets in the character's `Default Ability Sets`
4. assign the character's `Default Attribute Init Effect`

What happens:

- the character uses `OwnedAbilitySystemComponent`
- owner and avatar are both the character
- default ability sets are granted on the server
- init effect is applied on the server

This is a good path for:

- AI enemies
- very small single-player projects
- quick prototypes