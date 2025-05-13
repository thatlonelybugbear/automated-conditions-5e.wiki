## Rider statuses functionality
### Advantage on Strength or Dexterity saves against being knocked prone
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
value: radius=10;allies;singleAura;includeSelf;auraActor.abilities.cha.mod
```