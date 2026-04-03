## What This Plugin Is For

Myra is a helper layer on top of Unreal's Gameplay Ability System. It is designed so a user can do most setup in Blueprint and data assets instead of hand-writing the usual GAS boilerplate.

The plugin gives you:

- a ready-made `AbilitySystemComponent` subclass
- a ready-made base attribute set
- a ready-made base gameplay ability class
- a data asset for granting groups of abilities/effects/attribute sets
- an optional player-state setup for multiplayer
- an optional character-data workflow
- an editor wizard that generates new native attribute set classes for you

Important limitation:

- custom attribute sets are still native C++ classes in Unreal
- Myra helps by generating that code for you
- You still have to compile the project after generation