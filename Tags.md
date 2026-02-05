
The mod references various tags to determine certain behaviors.

## Item Tags

### `#rpgskills:not_placeable`

In the lock group UI, the mod tries to determine if an item is a placeable entity by checking if an entity exists with the same id. Placing an item in this tag prevents this behavior, and will make the item only appear as used, not placed.

## Block Tags

### `#rpgskills:non_skill_point_drop`

Blocks in this tag will not drop skill points proportional to their dropped XP.

## Entity Tags

### `#rpgskills:increases_level_cap`

Killing entities in this tag will raise the level cap, as well as display chat and screen messages.

### `#rpgskills:ignores_skill_source`

Entities in this tag will ignore [regional point limits](Points-%26-Levels#regional-point-limits), and will always drop their configured amount of skill points.

### `#rpgskills:boss_attribute_affected`

Entities in this tag will receive separate attribute modifications from the default monster attribute buffs.

## Order Tags

Skills, classes, and lock groups each have a `#rpgskills:order` tag that determines the order those elements are displayed in UIs, similar to the `#minecraft:tooltip_order` tag for vanilla enchantments.