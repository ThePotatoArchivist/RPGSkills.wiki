
## Overview

A **lock group** specifies a collection of interactions that will be gated behind certain skill requirements. The interactions that can be blocked currently are using items, using blocks, using entities, crafting items, and applying enchantments on anvil. A lock group can require multiple skills and have alternative unlock paths.

## UI

Lock groups are listed in their related skills in the skill menu. They list the objects that are unlocked and any additional skill requirements.

<img width="788" alt="Lock Group UI" src="https://github.com/user-attachments/assets/090d92d6-feff-46b5-bbc5-d08cc276eecf" />

Holding <kbd>Left Shift</kbd> (configurable) while hovering an item will display the requirements for various actions with it.

<img width="485" alt="Tooltip for an item with unlock requirements" src="https://github.com/user-attachments/assets/4c6e61f2-1344-49f6-83bd-7e7c3da13565" />

## Blockable Interactions

### Item

- Right-clicking with the item is prevented, including placing blocks
- The item cannot be used to mine blocks
- The item cannot be used to attack
- The item cannot be equipped to equipment slots, [Accessories](https://modrinth.com/mod/accessories) is supported
- The item does not grant attribute modifiers such as mining speed, attack damage, armor points, etc

### Block

- Right-clicking the block is prevented, for example opening chests & pressing buttons

### Crafting

- The item cannot be crafted
  - Supports crafting and smithing
  - Supports mechanical fusion from [L_Ender's Cataclysm](https://modrinth.com/mod/l_enders-cataclysm)
  - Supports all recipe types except carving from Bob's Mob Gear
  - Does not prevent redstone crafters, smelting, and most modded crafting

### Entity

- Right-clicking the entity is prevented, for example trading with villagers or mounting horses

### Enchantments

- The enchantment cannot be applied using an anvil

## UI

## JSON Format

Lock groups are defined at `data/<namespace>/rpgskills/lockgroup/<path>.json`

*Note: The comments are not valid JSON, they are only included to explain the format. A version without comments can be found at the bottom.*

```jsonc
{
  // Requirements to unlock the content in this lock group
  // This lock group requires 3 levels in dexterity and 6 levels in strength
  "requirements": [
    { "example:dexterity": 3 },
    { "example:strength": 6 }
  ],

  // Each object can have multiple entries for multiple unlock paths.
  // This lock group requires 4 vitality, AND 3 dexterity or 6 strength.
  "requirements": [
    { "example:vitality": 4 },
    {
      "example:dexterity": 3,
      "example:strength": 6
    }
  ],

  // Each of `items`, `blocks`, `entities`, `recipes`, and `enchantments` specifies a list of entries & tags to prevent those interactions

  "items": [
    "minecraft:stone",
    "#minecraft:buttons"
  ],

  "blocks": {
   
    // Each group can optionally include a message that appears when the player tries to perform this interaction
    "message": "You haven't learned how to craft",

    "entries": [
      "minecraft:crafting_table",
      "minecraft:anvil"
    ]
  },

  "entities": [
    "minecraft:villager"
  ],

  "enchantments": [
    "minecraft:aqua_affinity"
  ],

  // Item craft blocking is called `recipes` for legacy reasons
  "recipes": [
    "#minecraft:swords"
  ]

  // A section can be omitted if it is empty
}
```

### Example

```json
{
  "requirements": [
    { "example:dexterity": 3 },
    { "example:strength": 6 }
  ],
  "items": [
    "minecraft:stone",
    "#minecraft:buttons"
  ],
  "blocks": {
    "message": "You haven't learned how to craft",
    "entries": [
      "minecraft:crafting_table",
      "minecraft:anvil"
    ]
  },
  "entities": [
    "minecraft:villager"
  ],
  "enchantments": [
    "minecraft:aqua_affinity"
  ],
  "recipes": [
    "#minecraft:swords"
  ]
}
```