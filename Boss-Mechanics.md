## Overview

RPGSkills is designed for use in packs centered on defeating bosses. Defeating bosses has two effects: **raising the level cap** and **buffing monsters**. 

## Level Cap

To encourage players to fight bosses, there is a level cap that players cannot level up past until they defeat new types of bosses to raise the cap. If a player is at the level cap, they cannot pick up skill points until the cap is raised. Defeating the same boss multiple times will not raise the level cap, only the first defeat counts. Once all types of bosses are defeated, the level cap is removed and players can level up arbitrarily high. The base cap and cap increase are configurable, by default they are both set to 10.

<img width="764" alt="Skills UI with hint for level cap" src="https://github.com/user-attachments/assets/5cf7ca82-1dbe-40e2-9a8f-47ef6da5ab8b" />


## Buffs

Defeating new types of bosses also globally increases the difficulty by giving monsters stat buffs, by default +1 attack damage and +15% max health but everything is configurable. Bosses will also have separately configurable stat buffs applied to them. The default config expects 11 bosses so if you have a different number you probably want to modify the config for balancing.