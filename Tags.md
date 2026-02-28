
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

### `#rpgskills:repeated_defeat_ignores_custom_skill_drop`

Entities in this tag will only drop the amount of skill points configured in [`skill_points_entity`](Config#skill_points_entity) the first time they are defeated, and use the fallback formula subssequent times. The entity must also be in `#rpgskills:increases_level_cap` to have an effect, as only those entities are tracked.

### `rpgskills:boss`

Included in all of the above entity tags. In most cases, you should only need to add entities to this tag and not any of the above ones.

### `#rpgskills:proximity_defeat`

Entities in this tag will ignore how much damage players have dealt to it when dropping skill points and instead consider all players within [`proximity_defeat_range`](Config#proximity_defeat_range) to have dealt the maximum possible damage. This is useful for bosses where players never deal direct damage, such as [Qliphoth Awakening](https://modrinth.com/mod/qliphoth-awakening).

## Order Tags

Skills, classes, and lock groups each have a `#rpgskills:order` tag that determines the order those elements are displayed in UIs, similar to the `#minecraft:tooltip_order` tag for vanilla enchantments.