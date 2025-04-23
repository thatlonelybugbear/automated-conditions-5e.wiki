# Here be flags

Automated Conditions 5e will be going through any Active Effect which has module flags on, evaluating its effect changes values and if true, will affect the relevant roll.

## Flag Variants
### flags.automated-conditions-5e.ACTIONTYPE.MODE
This flag affects relevant rolls made by the actor who has this flag.

### flags.automated-conditions-5e.aura.ACTIONTYPE.MODE
This flag affects relevant rolls made by other actors whose token is within range of the aura's source token.
This type of flag needs at least a `radius` condition in the Effect's change field, ie `radius=10` which will set the radius of the aura to 10 (grid units)

### flags.automated-conditions-5e.grants.ACTIONTYPE.MODE
This flag affects relevant rolls made against the actor who has this flag — i.e., when this actor is the target of a roll.

## How to use
Step 1: Choose ACTIONTYPE

Replace ACTIONTYPE with one of the following:
- `all` – affects all rolls
- `attack` – affects attack rolls
- `check` – affects ability check rolls
- `damage` – affects damage rolls
- `save` – affects saving throws

You can also use more specific types:
- `concentration` – affects concentration checks
- `death` – affects death saves
- `initiative` – affects initiative rolls
- `skill` – affects skill checks
- `tool` – affects tool checks

Step 2: Choose MODE

Replace MODE with one of the following:
- `advantage` – grants advantage
- `disadvantage` – imposes disadvantage
- `bonus` – adds a bonus
- `critical` – forces a critical result
- `fumble` – forces a critical failure
- `success` – causes the roll to count as a success
- `fail` – causes the roll to count as a failure

Step 3: Add conditions in the Effect's value field.
All conditions will be evaluated against a sandbox and if the result is true, it will affect the relevant roll.

Needed for `aura` flags:
- `radius=Number;`, which will define the aura radius on grid units, i.e. `radius=10;` will limit the aura to 10 units around the source token.
- Extra functionality keywords:
  - `singleAura;` - Based on the Active Effect's name, when you add that keyword, AC5e will try to pick the best one. So only one same named aura will apply to relevant rolls, with the higher bonus (if numerical) _winning_, or if that sorting is not doable, the closest source to the rolling token.
  - `includeSelf;` - Using this keyword, the aura will affect the aura's source too.
  - `allies;` - the aura will affect only allies (of same disposition in comparison to the aura's source)
  - `enemies;` - the aura will affect only enemies (of different disposition in comparison to the aura's source)
    - not using either `allies` or `enemies` will apply the aura to all in radius.

Needed for any `bonus` flags:
- `bonus=XXX;` - the bonus to be applied to the roll. It can be:
  - `number`
  - `formula` including any roll data from:
    - the rolling actor when you use `@` or `rollingActor`, like `@abilities.cha.mod` or `rollingActor.abilities.dex.mod`
    - the target actor when you use `##` or `targetActor`, like `##attributes.spell.mod` or `targetActor.concentration.effects.size`
    - the aura source actor when you use `auraActor`, like `auraActor.attributes.ac.value`