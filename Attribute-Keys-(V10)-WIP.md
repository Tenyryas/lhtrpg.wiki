# WIP
Here's a list of attribute keys used in the system that could go handy for you with Active Effects:

# Player Character

## Health, Fate & other useful keys

* Current Health (HP): `data.health.value`
* Max Health (最大HP): `data.health.max`
* Current Fate points (因果力): `data.fate.value`
* Initial Fate points (初期因果力): `data.fate.max`

* Inventory max space: `data.inventory.maxSpace`
* Fatigue: `data.attributes.fatigue`
* Hate: `data.attributes.hate`

## Basic Scores and modifiers

* Base score: `data.attributes.<attribute>.value`
* Modifier:  `data.attributes.<attribute>.mod`

The `<attribute>` part is swapped with these, depending on the attribute you wish to access:
* `str` (Strength)
* `dex` (Dexterity)
* `pow` (Power)
* `int` (Intelligence)

## Ability checks

They can be accessed through the following attribute keys:

* Number of dice: `data.checks.<ability check>.dice`
* Modifier: `data.checks.<ability check>.mod`

The `<ability check>` part is swapped with these, depending on the ability check you wish to access:

* `athletics` (運動値)
* `endurance` (耐久値)
* `disable` (解除値)
* `operation` (操作値)
* `perception` (知覚値)
* `negotiation` (交渉値)
* `knowledge` (知識値)
* `analysis` (解析値)
* `evasion` (回避値)
* `resistance` (抵抗値)
* `accuracy` (命中値)

## Battle Status

* Attack Power (攻撃力): `data.battle-status.power.attack.mod`
* Magic Power (魔力): `data.battle-status.power.magic.mod`
* Restoration Power (回復力): `data.battle-status.power.restoration.mod`
* Physical Defense (物理防御力): `data.battle-status.defense.phys.mod`
* Magic Defense (魔法防御力): `data.battle-status.defense.magic.mod`
* Initiative (行動力): `data.battle-status.initiative.mod`
* Speed (移動力): `data.battle-status.speed.mod`


***


# Monsters

Most of the keys are the same for monsters as for Player Characters, with a few more added or changed:

* Rank (ランク): `data.rank`
* Identification Difficulty (識別難易度): `data.identification`
* Hate Multiplier (ヘイト倍率): `data.hateMultiplier`
* Evasion Check (回避値): `data.checks.evasion`
* Resistance Check (抵抗値): `data.checks.resistance`