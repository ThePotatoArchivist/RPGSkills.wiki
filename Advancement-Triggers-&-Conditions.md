[WIP]

The mod provides several advancement triggers & conditions for use in [jobs](Job).

## Triggers

### `rpgskills:break_block`

Triggered when breaking a block.

Uses the same conditions as `minecraft:placed_block`. If you are using Misode you can set the trigger to `Placed block` to set up the conditions and then replace the `trigger` field when you're done.

#### Example

This trigger will succeed when the player breaks any log block.

```json
"trigger": "rpgskills:break_block",
"conditions": {
  "location": [
    {
      "condition": "minecraft:location_check",
      "predicate": {
        "block": {
          "blocks": "#minecraft:logs"
        }
      }
    }
  ]
}
```

### `rpgskills:craft_item`

Triggered when crafting an item. Supports crafting, smelting, smithing, stonecutting, trading, and several modded recipes (see [[Compat]]).

Uses the same conditions as `minecraft:consume_item`. If you are using Misode you can set the trigger to `Consume item` to set up the conditions and then replace the `trigger` field when you're done.

#### Example

This trigger will succeed when the player crafts any sword.

```json
"trigger": "rpgskills:craft_item",
"conditions": {
  "item": {
    "items": "#minecraft:swords"
  }
}
```

## Conditions

### `rpgskills:is_monster`

Checks if an entity extends the `Monster` class in Java.

#### Fields

- `entity`: specifies the entity to check from the loot context.

#### Example

```json
{
  "condition": "rpgskills:is_monster",
  "entity": "this"
}
```

### `rpgskills:max_age`

Checks if a block has an `age` state that is set to the maximum value, such as a crop.

#### Fields

None

#### Example

```json
{
  "condition": "rpgskills:max_age"
}
```