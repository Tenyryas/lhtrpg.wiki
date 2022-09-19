# WIP
Here's a list of attribute keys used in the system that could go handy for you with Active Effects:

# Player Character

## Health, Fate & other useful keys

* Current Health (HP): `system.health.value`
* Max Health (最大HP): `system.health.max`
* Current Fate points (因果力): `system.fate.value`
* Initial Fate points (初期因果力): `system.fate.max`

* Inventory space modifier: `system.inventory.mod`
* Fatigue: `system.infos.fatigue`
* Hate: `system.infos.hate`

## Basic Scores and modifiers

* Base score: `system.attributes.<attribute>.value`
* Modifier:  `system.attributes.<attribute>.mod`

The `<attribute>` part is swapped with these, depending on the attribute you wish to access:
* `str` (Strength)
* `dex` (Dexterity)
* `pow` (Power)
* `int` (Intelligence)

## Ability checks

They can be accessed through the following attribute keys:

* Number of dice: `system.checks.<ability check>.dice`
* Modifier: `system.checks.<ability check>.mod`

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

* Attack Power (攻撃力): `system.battle-status.power.attack.mod`, `system.battle-status.power.attack.total`
* Magic Power (魔力): `system.battle-status.power.magic.mod`, `system.battle-status.power.magic.total`
* Restoration Power (回復力): `system.battle-status.power.restoration.mod`, `system.battle-status.power.restoration.total`
* Physical Defense (物理防御力): `system.battle-status.defense.phys.mod`, `system.battle-status.defense.phys.total`
* Magic Defense (魔法防御力): `system.battle-status.defense.magic.mod`, `system.battle-status.defense.magic.total`
* Initiative (行動力): `system.battle-status.initiative.mod`, `system.battle-status.initiative.total`
* Speed (移動力): `system.battle-status.speed.mod`, `system.battle-status.speed.total`


***


# Monsters

Most of the keys are the same for monsters as for Player Characters, with a few more added or changed:

* Rank (ランク): `system.rank`
* Identification Difficulty (識別難易度): `system.identification`
* Hate Multiplier (ヘイト倍率): `system.hateMultiplier`
* Evasion Check (回避値): `system.checks.evasion`
* Resistance Check (抵抗値): `system.checks.resistance`
* Physical Defense (物理防御力): `system.battle-status.defense.phys`
* Magic Defense (魔法防御力): `system.battle-status.defense.magic`
* Initiative (行動力): `system.battle-status.initiative`
* Speed (移動力): `system.battle-status.speed`