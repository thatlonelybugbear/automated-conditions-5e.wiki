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