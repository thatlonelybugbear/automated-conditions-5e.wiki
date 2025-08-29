## Table of Contents

- [Aura of Protection](#aura-of-protection)
- [Blood Frenzy](#blood-frenzy)
- [Bloodied Frenzy](#bloodied-frenzy)
- [Charger (incomplete)](#charger-incomplete)
- [Danger Sense](#danger-sense)
- [Disciple of Life](#disciple-of-life)
- [Dwarven Resilience](#dwarven-resilience)
- [Hunter's Mark](#hunters-mark)
- [Magic Resistance](#magic-resistance)
- [Pack Tactics](#pack-tactics)
- [Protection from Evil and Good](#protection-from-evil-and-good)
- [Thrown Weapon Fighting Style](#thrown-weapon-fighting-style)
- [Random Examples of Functionality](#random-examples-of-functionality)
  - [Advantage on Strength or Dexterity saves against being knocked prone](#advantage-on-strength-or-dexterity-saves-against-being-knocked-prone)
  - [Aura of Save Disadvantage](#aura-of-save-disadvantage)
<hr>

> 💡 The active effect's change mode doesn't matter currently. Recommendation, use Override.

## Aura of Protection
```json
key: flags.automated-conditions-5e.aura.save.bonus

value: bonus=auraActor.abilities.cha.mod; radius=auraActor.details.level < 18 ? 10 : 30; allies; singleAura; includeSelf
```
## Blood Frenzy
```json
key: flags.automated-conditions-5e.attack.advantage

value: opponentActor.attributes.hp.pct < 100
```
## Bloodied Frenzy
```json
//entry one
key: flags.automated-conditions-5e.attack.advantage

value: opponentActor.statuses.bloodied || opponentActor.attributes.hp.pct < 50

//entry two
key: flags.automated-conditions-5e.save.advantage

value: opponentActor.statuses.bloodied || opponentActor.attributes.hp.pct < 50
```
## Charger (incomplete)
```
key: flags.automated-conditions-5e.damage.bonus

value: bonus='1d8'; actionType.mwak && movementLastSegment >= 10
```
## Danger Sense
```json
key: flags.automated-conditions-5e.save.advantage

value: ability.dex && !rollingActor.statuses.incapacitated
```
## Disciple of Life
```json
key: flags.automated-conditions-5e.damage.bonus

value: bonus=2 + castingLevel; isSpell && defaultDamageType.healing
```
## Dwarven Resilience
```json
key: flags.automated-conditions-5e.save.advantage

value: riderStatuses.poisoned
```
## Hunter's Mark
```json
key: flags.automated-conditions-5e.grants.damage.bonus

value: bonus='1d6[force]'; effectOriginTokenId === tokenId && hasAttack;

setup: Activity applies an Active Effect on a target, then the source actor can get a bonus to damage rolls against their mark!
```
## Magic Resistance
```json
key: flags.automated-conditions-5e.save.advantage

value: mgc
```
## Pack Tactics
```json
key: flags.automated-conditions-5e.attack.advantage

value: checkNearby(opponentId, 'different', 5, {count:distance <= 5 ? 2 : 1}) 
```
## Protection from Evil and Good
```json
key: flags.automated-conditions-5e.grants.disadvantage.attack

value: ['aberration', 'celestial', 'elemental', 'fey', 'fiend'].some(type => rollingActor.creatureType.includes(type));
```
## Thrown Weapon Fighting Style by @Michael 
```json
key: flags.automated-conditions-5e.damage.bonus

value: bonus=2; activity.attackMode.includes('thrown');
```

## Rider statuses functionality
### Advantage on Strength or Dexterity saves against being knocked prone
If an activity would trigger a save against applying an effect to add prone status, you can affect the relevant roll by using
```json
key: flags.automated-conditions-5e.save.advantage

value: riderStatuses.prone && ['dex', 'str'].includes(options.ability);
//or
value: riderStatuses.prone && ['dex', 'str'].some(a=>ability[a]);
```
### Aura of save disadvantage
If an enemy creature within 60 units of distance rolls a save associated with an activity doing Fire or Radiant damage, they get disadvantage;
```json
key: flags.automated-conditions-5e.aura.save.disadvantage

value: radius=60; enemies; ['fire', 'radiant'].some(d=>damageTypes[d])
//or
value: radius=60; enemies; fire; radiant;
```