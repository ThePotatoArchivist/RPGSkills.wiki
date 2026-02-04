[WIP]

## Overview

Various interactions in the world will drop skill points. Each time you collect enough points you will gain skill levels, and the number of points required to level up increases with your level. These levels can be spent to upgrade skills, but this does not decrease the level up cost. For example, a player can be at level 5 but only have 2 spendable levels because they spent 3 levels previously.

<img width="128" height="128" alt="skill_orb" src="https://github.com/user-attachments/assets/f34bea64-f914-46ae-b4cb-0a540e459d6a" />

<br />

<img width="445" height="440" alt="Skill Point Orbs" src="https://github.com/user-attachments/assets/6e45ad4f-44f4-46bd-8446-90145da679c2" />

## UI

When the player picks up skill points, the XP bar will briefly be replaced with the skill bar which displays progress to the next level and the number of spendable levels the player has.

<img width="573" height="124" alt="image" src="https://github.com/user-attachments/assets/53deb681-f0a0-4ef8-84b9-0fe6d465624f" />


The player's current level, progress, and spendable levels can be viewed in the skills menu, by default bound to <kbd>O</kbd>.

<img width="541" height="702" alt="Skills UI" src="https://github.com/user-attachments/assets/ba8875e6-cec3-4438-8ef4-5af1e4066aff" />

## Sources

- Killing mobs will drop skill points proportional to the amount of XP they would normally drop, by default half (configurable). Skill point drops from mobs are subject to [Regional Point Limits](#regional-point-limits).
- Mining ores will drop skill points proportional to the amount of XP they would normally drop, by default half
- Advancements will give skill points proportional to the amount of XP they would normally drop, by default the same
- Breeding animals will drop by default 1-2 skill points
- Fishing will drop by default 1-3 skill points
- Skills can unlock jobs which provide tasks players can complete to earn skill points. See [[Job]] for more information

## Regional Point Limits

To prevent players from building mob farms for skill points, there are a limited number of points available per player from killing mobs per region. Each chunk, structure, and mob spawner has its own limit.

## Level Cap

There is a level cap that players cannot level up past until they defeat new types of bosses to raise the cap. See [[Boss Mechanics]] for more information.