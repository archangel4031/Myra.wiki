There are two situations:

- you want to use the built-in base attributes only
- you want to add your own custom attributes

### Using only the built-in base attributes

You already have:

- `Health`
- `MaxHealth`
- `Mana`
- `MaxMana`
- `Stamina`
- `MaxStamina`
- `Damage`
- `Healing`

If these are enough, you do not need to generate any new attribute set.
### Creating a custom attribute set with the wizard

This is the beginner-friendly path for adding custom attributes without hand-writing the class.

#### Step 9: Create a `Myra Attribute Definition` data asset

1. Right-click in the Content Browser.
2. Choose `Miscellaneous -> Data Asset`.
3. Pick `Myra Attribute Definition`.
4. Name it something like `DA_CombatAttributes`.

Fill these fields:

- `AttributeSetName`
  - example: `Combat`
- `Attributes`
  - add one entry per attribute

Each attribute entry includes:

- `AttributeName`
- `DefaultValue`
- `bCreateMaxAttribute`
- `MaxDefaultValue`
- `bReplicated`
- `bIsMetaAttribute`
- `Tooltip`

Examples:

- `Armor`
  - default `10`
  - create max attribute `false`
- `Shield`
  - default `50`
  - create max attribute `true`
  - max default `50`
- `IncomingBleed`
  - mark as meta attribute if you want to process it manually later

Rules enforced by validation:

- names cannot be empty
- names must start with a letter
- names must be alphanumeric or underscore
- names cannot be duplicated

#### Step 10: Run the Attribute Set Wizard

1. In the editor menu, open `Tools -> Myra -> Attribute Set Wizard...`
2. Select your `Myra Attribute Definition` asset.
3. Choose an output directory.
4. Decide whether overwriting is allowed.
5. Click `Generate Attribute Set`.

What the wizard does:

- creates a new `.h`
- creates a new `.cpp`
- writes replication code
- writes accessors
- writes clamping code for max attributes
- writes placeholder meta-attribute handling code

#### Step 11: Compile the project

After generation, compile the project by one of these methods:

1. click the Unreal editor `Compile` button
2. use Live Coding
3. build from Visual Studio or Rider

Until you compile, Unreal does not know about the new native class.

#### Step 12: Add the generated class to an ability set

Once compiled:

1. reopen your Myra ability set asset
2. add the generated attribute set class in `Granted Attribute Sets`

That is what actually places the new attribute set instance on the ASC at runtime.