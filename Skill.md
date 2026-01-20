## Overview

Levels can be spent to upgrade **skills**. Each skill has a number of **skill levels**. Each skill level can contain attribute modifiers (such as enhanced speed, attack damage, etc.) and jobs, as well as unlock lock groups.

## JSON Format

Skills are defined at `data/<namespace>/rpgskills/skill/<path>.json`

<!--*Required

(root object)  
- `icon`* An item id or item stack
- `name`* A string
- `levels`* A mapping of number to level definition
  - The number of the level as a string, must be ≥1
    - `attributes` A mapping of attribute id to modifier
      - An attribute id
        - `amount`
        - `operation`: `
    - `jobs` An array of [[Job]] ids-->

```jsonc
{
  // Name of the skill
  "name": "Example Skill",
  
  // Item for the skill's icon, can also be an item stack with id and components
  "icon": "minecraft:potato",

  // Defines the levels of the skill
  "levels": {

    // Must be >= 1
    "1": {

      // Attributes the player receives when reaching this skill level
      "attributes": {

        // Default operation is add_value
        "minecraft:generic.armor": 1,

        // All operations are add_value, add_multiplied_base, add_multiplied_total
        // See https://minecraft.wiki/w/Attribute#Modifiers for more information
        // Modifier IDs are automatically generated and do not need to be specified
        "minecraft:generic.attack_speed": {"amount": 0.05, "operation": "add_multiplied_base"}
      }
    },

    // Empty levels can be skipped (here there is no level 2)

    "3": {
    
      // Array of jobs the player unlocks by reaching this level
      "jobs": [
        "rpgserver:example_job"
      ]
    },

    // The highest skill will determine the max level
    "10": {}
  }
}
```

### Example

```json
{
  "name": "Example Skill",
  "icon": "minecraft:potato",
  "levels": {
    "1": {
      "attributes": {
        "minecraft:generic.armor": 1,
        "minecraft:generic.attack_speed": {"amount": 0.05, "operation": "add_multiplied_base"}
      }
    },
    "3": {
      "jobs": [
        "rpgserver:example_job"
      ]
    },
    "10": {}
  }
}
```