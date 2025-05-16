## Expanded Conditions (default off)
- `Dodging`: Attacker disadvantage if target not incapacitated, restrained and can see attacker. Also advantage on dex saves.
- `Hiding`: Advantage on attacks rolls.

## Enviromental Hazards (default off)
- `Burning`: A burning creature or object takes 1d4 Fire damage at the start of each of its turns.
- `Suffocating`:  A suffocating creature gains 1 Exhaustion level at the end of each of its turns.

## Armor automation (default off)
- Ability Checks, Saves and Attack Rolls for (STR || DEX) based rolls, if the Actor is not proficient in the equipped suit of Armor.
- Imposes disadvantage on Stealth checks when the relevant property of the Armor is selected.
  - From dnd5e v3.1.2 onwards, any Equipment type Item can impose stealth disadvantage too, not only suits of armor.

## Range automation (default off)
- Attacking with a ranged weapon at long range imposes disadvantage on the roll (Long Range).
- Attacking with a ranged weapon, when an enemy is adjacent, imposes disadvantage on the roll (Nearby Foe).
- Added a separate setting for Nearby Foe (default off).
- Attacking with a ranged weapon at a distance longer than the long range, imposes a fail on the roll (Out of Range).
  - `Crossbow Expert` (Ignores Nearby Foe disadvantage). To use add on the Actor, either:
    - AE with a `flags.automated-conditions-5e.crossbowExpert| Override | 1` or
    - Item named Crossbow Expert
  - `Sharpshooter` flag (Ignore Long Range disadvantage). To use add on the Actor, either:
    - AE with a `flags.automated-conditions-5e.sharpShooter | Override | 1` or
    - Item named Sharpshooter

## Show AC5e tooltips for both Roll Dialog and Chat messages or any combination of these (default both).

## Exhaustion automation (default on)
- Automates only 5e `legacy` exhaustion rules.

## Encumbrance automation (default off)
Dnd5e v3.x system offers a setting for Encumbrance rules. If that is set to Variant, and you turn this AC5e setting on, ability checks, attack rolls, and saving throws that use Strength, Dexterity, or Constitution will have disadvantage.

## Targeting options (default From source only)
When 0 or more than 1 targets are selected, AC5e will not be able by default to calculate correctly advantageMode/damageMode for Attack Rolls, and this is done based on the first of the game.user.targets only. There is now a setting for the GM to decide how AC5e will deal with targeting and rolling an Attack or Damage, or try to Use an Item that has an attack and Target any of the Individual target options in its details tab. The options are as follows:
- `Use only source actor conditions`: The advantageMode/damageMode will be calculated based on effects/conditions etc on the Source actor only (default option),
- `Cancel roll silently`: Will cancel the incoming Roll or Item use! (Use with caution).
- `Cancel roll with warning`: Will cancel the incoming Roll or Item use and display a warning!

## For D&D5e v3.1+
Conditions affecting concentration saving throws.
- Exhaustion 3-5 applies disadvantage.
- Heavy Encumbrance applies disadvantage.
- War Caster named Item applies advantage.