# **STATY**

**Použité pluginy:** SCore, EcoSkills, ItemAttributes (Custom)

Typy statov:
* **BASE** - Main staty, ovplyvňujúce gameplay aj mimo boja
* **BASE_DAMAGE** - Staty ktoré dávajú percentuálny boost k danému damagu.
* **ITEM_DAMAGE** - Staty ktorý dávajú čistý bonus k poškodeniu. (pri zbraniach)
* **CRITICAL** - Critical Chance a Damage
* **MISC** - Ostatné staty

## BASE
#### HEALTH
id: `health`

- Stat sa dá vylepšovať v /upgrade
- 1 bod v state == +1 Max HP

#### DEFENSE
id: `defense`

- Pridané v Hypercube v1.2
- Používá sa zatiaľ len v zopár itemoch
- 1 bod v skille == +1% Total Damage Resistance

#### ATTACK SPEED
id: `attack_speed`

- Pridané v Hypercube v1.2 (Predtým len vanilla attribute)
- 1 bod v skile == +1% Attack Speed
- Iba pre melee zbrane

#### MOVEMENT SPEED
id: `speed`

- Pridané v Hypercube v1.2 (Predtým len vanilla attribute)
- 1 bod v skile == +1% Rýchlosť pohybu
- Iba pre melee zbrane

## BASE_DAMAGE

Pre lepšie pochopenie pozri [typy poškodenia](https://github.com/Foxagone/hypercube/wiki/Po%C5%A1kodenie#typy-po%C5%A1kodenia).

#### DEXTERITY
id: `dexterity`

- Stat sa dá vylepšovať v /upgrade
- 1 bod v state == +1% Speciálního Poškození

#### STRENGTH
id: `strength`

- Stat sa dá vylepšovať v /upgrade
- 1 bod v state == +1% Fyzického Poškození

#### WISDOM
id: `wisdom`

- Stat sa dá vylepšovať v /upgrade
- 1 bod v state == +1% Kouzelného Poškození

## ITEM_DAMAGE

Pre lepšie pochopenie pozri [typy poškodenia](https://github.com/Foxagone/hypercube/wiki/Po%C5%A1kodenie#typy-po%C5%A1kodenia).

#### ATTACK DAMAGE
id: `attack_damage`

- Poškodenie útoku; pri melee zbraniach
- 1 bod v state == +1 Damage Bonus

#### SPECIAL_DAMAGE
id: `special_damage`

- Špeciálne Poškodenie; pri ranged zbraniach
- 1 bod v state == +1 Damage Bonus

#### SPELL_POWER
id: `spell_power`

- Kouzelné Poškodenie; pri magic zbraniach
- 1 bod v state == +1 Damage Bonus

## CRITICAL

#### CRITICAL CHANCE
id: `crit_chance`

- V /upgrade je `crit_chance` a `crit_damage` spolu ako "Štěstí"
- 1 bod v state == +1% Šance na Krit. Zásah

#### CRITICAL DAMAGE
id: `crit_damage`

- V /upgrade je `crit_chance` a `crit_damage` spolu ako "Štěstí"
- 1 bod v state == +1% Poškodenie Krit. Zásahu (Default = 150%)

## MISC

#### FEROCITY
id: `ferocity`

- Experimental stat v Hypercube v1.2
- 1 bod v state == +1% Šanca že zasiahneš 2x naraz

#### SKILL BOOST
id: `{skill}_boost`
_{skill} = názov daného skillu_

- Pridané v Hypercube v1.2
- 1 bod v state == +1% XP Multiplier z daného Skillu

#### LOYALTY
id: `loyalty`

- Pridané v Hypercube v1.2
- 1 bod v state == +1% Multiplier pre Pet XP













