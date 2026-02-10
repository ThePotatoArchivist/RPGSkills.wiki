## Overview

Levels can be spent to upgrade **skills**. Each skill has a number of **skill levels**. Each skill level can contain attribute modifiers (such as enhanced speed, attack damage, etc.) and jobs, as well as unlock lock groups.

## UI

The player's skill levels can be viewed in the skills menu, by default bound to <kbd>O</kbd>.

<img width="541" alt="Skills UI" src="https://github.com/user-attachments/assets/ba8875e6-cec3-4438-8ef4-5af1e4066aff" />

The button on the right of each skill will spend one spendable level to upgrade that skill.

Click on a skill to open the skill's menu, which shows what gets unlocked by each level in that skill.

<img width="787" alt="Skill UI" src="https://github.com/user-attachments/assets/3d7e5223-71ed-40a0-8459-8924a6787b5b" />


## JSON Format

Skills are defined at `data/<namespace>/rpgskills/skill/<path>.json`

*Note: The comments are not valid JSON, they are only included to explain the format. A version without comments can be found at the bottom.*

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
        "example:job1"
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
        "example:job1"
      ]
    },
    "10": {}
  }
}
```