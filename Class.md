## Overview

When a player first joins the world, they may pick one of many **classes**. A class gives a player starting skill levels. Class choice is permanent, but since it only affects the player's starting levels, it is only meant to give the player a starting direction, and they are free to invest points wherever they like afterwards.

The player's starting level is the total of starting skill levels. For example if a class starts with 2 levels in dexterity & 3 levels in strength, the player will start at level 5.

## UI

When a player joins the world for the first time, they will be presented with a dialog to view all the classes and choose one.

<img width="809" alt="Class selection dialog" src="https://github.com/user-attachments/assets/775ccecd-1ef7-4c42-a67b-1c6fb15fae40" />


## JSON Format

Classes are defined at `data/<namespace>/rpgskills/class/<path>.json`

*Note: The comments are not valid JSON, they are only included to explain the format. A version without comments can be found at the bottom.*

```jsonc
{
  // Name of the class
  "name": "Example",

  // Item for the class's icon, can also be an item stack with id and components
  "icon": "minecraft:stone",

  // Description of the class
  "description": "This is an example class",

  // The skill levels a player will start with by choosing this skill
  "starting_levels": {
    "example:dexterity": 1,
    "example:strength": 3
    
    // All unspecified skills will default to 0
  }
}
```

### Example

```json
{
  "name": "Example",
  "icon": "minecraft:stone",
  "description": "This is an example class",
  "starting_levels": {
    "example:dexterity": 1,
    "example:strength": 3
  }
}
```