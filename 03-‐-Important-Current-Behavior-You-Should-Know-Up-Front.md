These points matter during setup:

1. Myra does not automatically bind Enhanced Input actions to gameplay tags for you.
2. Myra's pawn extension component is not auto-hooked by `AMyraCharacter`; if you use it, you must wire its readiness functions manually.
3. Health reaching `0` sends `GameEvent.Death`, but the base code does not automatically add `State.Dead`.
4. The built-in base attribute set already exists on `AMyraPlayerState` and on the owned-ASC version of `AMyraCharacter`.
5. The editor wizard generates new C++ files, then you compile the project.
6. The editor module does not fully register custom asset factories yet, so the safest way to create Myra data assets is through `Miscellaneous -> Data Asset`.