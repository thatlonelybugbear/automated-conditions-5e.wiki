## Rider statuses functionality
### Advantage on Strength or Dexterity saves against being knocked prone
If an activity would trigger a save against applying an effect to add prone status, you can affect the relevant roll by using
```
key: flags.automated-conditions-5e.save.advantage
mode: Override
value: riderStatuses.prone && (dex || str)
```

***

## Auras functionality
### Aura of Protection
```
key: flags.automated-conditions-5e.aura.save.bonus
mode: Override
value: bonus=auraActor.abilities.cha.mod; radius=10; allies; singleAura; includeSelf
```

***

## Grant bonus functionality
### Mark a creature
If an item/activity applies an Active Effect on a target, then the source actor can get a bonus to damage rolls against their mark via
```
key: flags.automated-conditions-5e.grants.damage.bonus
mode: Override
value: bonus=1d6; effectOriginTokenId === tokenId && (mwak || rwak)
```
This will add an extra 1d6 of the base weapon damage type, when the attacker is the source of the mark, and attacks with a melee or weapon ranged attack.
Designate specific damage type, by using `1d8[fire]` for example.

***

## Pack Tactics
```
key: flags.automated-conditions-5e.attack.advantage
mode: Override
value: (distance > 5 && checkNearby(opponentId, 'different', 5, {count: 1})) || (distance <= 5 && checkNearby(opponentId, 'different', 5, {count: 2}))
```
You have advantage on attacks if:
- attacking a creature more than 5 ft away and there is an *enemy* of the target within 5 ft of it
- attacking a creature less than 5 ft away and there are at least 2 (you are one of those) *enemies* of the target within 5 ft of it
  - should be working with the metric system too, so adjust accordingly!