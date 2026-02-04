RPGSkills revolves around several main concepts: points & levels, skills, lock groups, classes, and jobs.

## [[Points & Levels]]

Various interactions in the world such as killing mobs and mining ores will drop **skill points**. Each time you collect enough points you will gain **skill levels**, and the number of points required to level up increases with your level. These levels can be spent to upgrade skills, but this does not decrease the level up cost. For example, a player can be at level 5 but only have 2 **spendable levels** because they spent 3 levels previously.

<img width="128" height="128" alt="skill_orb" src="https://github.com/user-attachments/assets/f34bea64-f914-46ae-b4cb-0a540e459d6a" />

<br />

<img width="445" height="440" alt="Skill Point Orbs" src="https://github.com/user-attachments/assets/6e45ad4f-44f4-46bd-8446-90145da679c2" />

### [[Boss Mechanics]]

RPGSkills is designed for use in packs centered on defeating bosses. To encourage players to fight bosses, there is a **level cap** that players cannot level up past until they defeat new types of bosses to raise the cap. Defeating new types of bosses also globally increases the difficulty by giving monsters stat buffs.

## [[Skill]]

Levels can be spent to upgrade **skills**. Each skill has a number of **skill levels**. Each skill level can contain attribute modifiers (such as enhanced speed, attack damage, etc.) and jobs, as well as unlock lock groups.

Example: Dexterity level 2 unlocks increases movement speed by 5%

<img width="541" height="702" alt="Skills UI" src="https://github.com/user-attachments/assets/ba8875e6-cec3-4438-8ef4-5af1e4066aff" />

## [[Lock Group]]

A **lock group** specifies a collection of interactions that will be gated behind certain skill requirements. The interactions that can be blocked currently are using items, using blocks, using entities, crafting items, and applying enchantments on anvil. A lock group can require multiple skills and have alternative unlock paths.

Example: A lock group requires Dexterity 2 and Vitality 1 to use a bow

<img width="485" height="285" alt="Tooltip for an item with unlock requirements" src="https://github.com/user-attachments/assets/4c6e61f2-1344-49f6-83bd-7e7c3da13565" />

## [[Class]]

When a player first joins the world, they may pick one of many **classes**. A class gives a player starting skill levels. Class choice is permanent, but since it only affects the player's starting levels, it is only meant to give the player a starting direction, and they are free to invest points wherever they like afterwards.

Example: An archer class starts with 2 levels in Dexterity and 1 level in Vitality

<img width="809" height="540" alt="Class selection dialog" src="https://github.com/user-attachments/assets/775ccecd-1ef7-4c42-a67b-1c6fb15fae40" />

## [[Job]]

**Jobs** provide tasks that players can complete to gain skill points. Each job has a number of **tasks**, a skill point reward, and a cooldown. Each task involves doing something in the world a certain number of times. After completion, the job cannot be progressed again until the cooldown finishes.

Example: A fletching job requires the player to break 64 gravel and craft 32 arrows, rewarding the player with 8 skill points and going on a 3 minute cooldown

<img width="806" height="488" alt="Job UI" src="https://github.com/user-attachments/assets/9bba1231-00c9-450c-9680-e89490547400" />
