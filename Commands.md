The mod adds a `/skills` command to manipulate various values in the mod's systems.

`<XXXX>` means a required argument, `[XXXX]` means an optional one. The braces and brackets should not be included when running the commands.

## Skills

`/skills list`  
Lists all skills registered in the world

## Skill Level  
Commands to manage how many levels in each skill a player has

`/skills skilllevel <player> <skill> get`  
Gets how many levels the player has in the specified skill

`/skills skilllevel <player> <skill> add <amount>`  
Adds the specified amount of levels to that skill for that player

`/skills skilllevel <player> <skill> set <amount>`  
Sets the number of levels that player has in that skill to the specified amount

## Points

Commands to manage how many points a player has

`/skills points <player> set <amount>`  
Sets the number of points the specified player has to the specified amount

`/skills points <player> add <amount>`  
Adds the specified number of points to that player

## Spendable levels

Commands to manage how many spendable levels a player has

`/skills spendablelevels <player> set <amount>`  
Sets the number of spendable levels the specified player has to the specified amount

`/skills spendablelevels <player> add <amount>`  
Adds the specified number of spendable levels to that player

## Class

Commands to manage a player's class

`/skills class reset <player>`  
Resets a player's class, opening the class selection screen for them. This resets all their skills to their selected class and refunds all their spendable levels.

`/skills class set <player> <class>`  
Sets that player's class to the specified class. This resets all their skills to that class and refunds all their spendable levels.

## Bosses

Commands to manage bosses

`/skills bosses list`  
Lists all the types of bosses that have been defeated

`/skills bosses list all`  
Lists all the types of bosses that can be defeated to raise the level cap

`/skills bosses reset`  
Clears the defeated bosses, setting the level cap back to its base value

`/skills bosses add <entity id>`  
Adds a type of boss to the defeated bosses list, increasing the level cap accordingly

`/skills bosses remove <entity id>`  
Adds a type of boss to the defeated bosses list, decreasing the level cap accordingly

## Despawn

`/despawn <entity>`

Despawns an entity. This notably avoids any side effects of the entity's death, including raising the level cap.
