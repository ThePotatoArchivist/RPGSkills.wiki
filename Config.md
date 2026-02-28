The config file controls various global values. It is entirely server-side and does not need to match on the client. It is located at `config/rpgskills.json` and will be automatically created on first run.

## Skill Point Limits

### `skill_points_chunk`

An integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs naturally spawned in each chunk.

Default: 7

### `skill_points_spawner`

An integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs spawned from each spawner.

Default: 20

### `skill_points_structure`

A map of structure tag name to integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs spawned in each structure in that tag.

Default:  
`rpgskills:skill/mid`: 30  
`rpgskills:skill/hard`: 50  
`rpgskills:skill/boss`: 80  

### `skill_points_structure_default`

An integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs spawned in each structure that does not fallinto any of the above rags.

Default: 7

## Skill Point Drops

### `skill_points_entity`

A map of entity tag name to integer ≥0 specifying the number of skill points any mob in that tag should drop.

Default:  
`rpgskills:bosses/miniboss`: 10  
`rpgskills:bosses/basic`: 30  
`rpgskills:bosses/early`: 500  
`rpgskills:bosses/mid`: 800  
`rpgskills:bosses/final`: 4000

### `skill_point_divisor_entity_default`

An integer ≥1. For any entity not in the above tags, its XP drop amount will be ceiling-divided by this value to determine how many skill points it should drop.

Default: 2

### `skill_point_max_entity_default`

An integer ≥0 specifying the maximum skill points an entity not in the above tags can drop.

Default: 100

### `skill_point_divisor_block`

An integer ≥1. For any XP-dropping block, its XP drop amount will be ceiling-divided by this value to determine how many skill points it should drop.

Default: 2

### `skill_point_divisor_advancement`

An integer ≥1. For any advancement that gives XP, its XP amount will be ceiling-divided by this value to determine how many skill points it should give.

Default: 1

### `skill_points_from_fishing`

An [int provider](https://minecraft.wiki/w/Template:Nbt_inherit/int_provider) specifying how many skill points fishing should give.

Default: uniform 1-3

### `skill_points_from_breeding`

An [int provider](https://minecraft.wiki/w/Template:Nbt_inherit/int_provider) specifying how many skill points breeding animals should give.

Default: uniform 1-2

### `proximity_defeat_range`

An integer ≥0 specifying how close in a cubic radius players must be to a proximity-defeated entity to be be considered a defeater. See [`#rpgskills:proximity_defeat`](Tags#rpgskillsproximity_defeat) for more details.

Default: 100

## Level Cap

### `level_cap_base`

An integer ≥0 specifying what the starting level cap should be before any bosses are defeated.

Default: 10

### `level_cap_increase_per_boss`

An integer ≥0 specifying how much the level cap should increase each time a new type of boss is defeated.

Default: 10

### `level_cap_remove_boss_count`

An integer ≥-1 specifying how many bosses must be defeated to remove the level cap. 0 means there is no level cap. -1 is a special value which means all bosses must be defeated.

Default: -1

## Attribute Increases

### `attribute_increase_per_boss`

A map of entity attribute to attribute modifier (without an id). Monsters spawned in the world will receive these attribute modifiers multiplied by the number of bosses defeated. Putting just a number for an attribute will default to `add_value`.

Default:  
`minecraft:generic.attack_damage`: +1  
`minecraft:generic.max_health`: +15%

### `attribute_increases_boss`

A list of maps of entity attribute to attribute modifier (without id). Bosses spawned in the world will receive the attribute modifiers of the list item based on the number of bosses defeated. For example, if 3 types of bosses have been defeated then new bosses will receive attribute modifiers from the fourth map in the list. Putting just a number for an attribute will default to `add_multiplied_base`. If the number of bosses defeated is greater than the length of the list it will use the last item.

Default:

| Bosses Defeated | `minecraft:generic.max_health` | `minecraft:generic.armor` | `minecraft:generic.attack_damage` |
| --------------- | ------------------------------ | ------------------------- | --------------------------------- |
|  0 | -45% | -50% | -75% |
|  1 | -25% | -30% | -72% |
|  2 | -10% | -15% | -65% |
|  3 | +0% | +0% | -55% |
|  4 | +5% | +8% | -35% |
|  5 | +10% | +15% | -18% |
|  6 | +15% | +20% | +0% |
|  7 | +20% | +25% | +8% |
|  8 | +25% | +30% | +15% |
|  9 | +30% | +35% | +22% |
| 10 | +35% | +40% | +30% |

## Default config

```json
{
  "attribute_increase_per_boss": {
    "minecraft:generic.attack_damage": 1.0,
    "minecraft:generic.max_health": {
      "amount": 0.15,
      "operation": "add_multiplied_base"
    }
  },
  "attribute_increases_boss": [
    {
      "minecraft:generic.armor": -0.5,
      "minecraft:generic.attack_damage": -0.75,
      "minecraft:generic.max_health": -0.45
    },
    {
      "minecraft:generic.armor": -0.3,
      "minecraft:generic.attack_damage": -0.72,
      "minecraft:generic.max_health": -0.25
    },
    {
      "minecraft:generic.armor": -0.15,
      "minecraft:generic.attack_damage": -0.65,
      "minecraft:generic.max_health": -0.1
    },
    {
      "minecraft:generic.armor": 0.0,
      "minecraft:generic.attack_damage": -0.55,
      "minecraft:generic.max_health": 0.0
    },
    {
      "minecraft:generic.armor": 0.08,
      "minecraft:generic.attack_damage": -0.35,
      "minecraft:generic.max_health": 0.05
    },
    {
      "minecraft:generic.armor": 0.15,
      "minecraft:generic.attack_damage": -0.18,
      "minecraft:generic.max_health": 0.1
    },
    {
      "minecraft:generic.armor": 0.2,
      "minecraft:generic.attack_damage": 0.0,
      "minecraft:generic.max_health": 0.15
    },
    {
      "minecraft:generic.armor": 0.25,
      "minecraft:generic.attack_damage": 0.08,
      "minecraft:generic.max_health": 0.2
    },
    {
      "minecraft:generic.armor": 0.3,
      "minecraft:generic.attack_damage": 0.15,
      "minecraft:generic.max_health": 0.25
    },
    {
      "minecraft:generic.armor": 0.35,
      "minecraft:generic.attack_damage": 0.22,
      "minecraft:generic.max_health": 0.3
    },
    {
      "minecraft:generic.armor": 0.4,
      "minecraft:generic.attack_damage": 0.3,
      "minecraft:generic.max_health": 0.35
    }
  ],
  "level_cap_base": 10,
  "level_cap_increase_per_boss": 10,
  "level_cap_remove_boss_count": -1,
  "proximity_defeat_range": 100,
  "skill_point_divisor_advancement": 1,
  "skill_point_divisor_block": 2,
  "skill_point_divisor_entity_default": 2,
  "skill_point_max_entity_default": 100,
  "skill_points_chunk": 7,
  "skill_points_entity": {
    "rpgskills:bosses/basic": 30,
    "rpgskills:bosses/dlc": 8000,
    "rpgskills:bosses/early": 500,
    "rpgskills:bosses/final": 4000,
    "rpgskills:bosses/mid": 800,
    "rpgskills:bosses/miniboss": 10
  },
  "skill_points_from_breeding": {
    "type": "minecraft:uniform",
    "max_inclusive": 2,
    "min_inclusive": 1
  },
  "skill_points_from_fishing": {
    "type": "minecraft:uniform",
    "max_inclusive": 3,
    "min_inclusive": 1
  },
  "skill_points_spawner": 20,
  "skill_points_structure": {
    "rpgskills:skill/boss": 80,
    "rpgskills:skill/hard": 50,
    "rpgskills:skill/mid": 30
  },
  "skill_points_structure_default": 7
}
```