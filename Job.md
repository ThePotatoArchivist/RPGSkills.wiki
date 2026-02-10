## Overview

**Jobs** provide tasks that players can complete to gain skill points. Each job has a number of **tasks**, a skill point reward, and a cooldown. Each task involves doing something in the world a certain number of times. After completion, the job cannot be progressed again until the cooldown finishes.

## UI

The player's current jobs can be viewed in the jobs menu, by default bound to <kbd>J</kbd>.

<img width="806" alt="Job UI" src="https://github.com/user-attachments/assets/9bba1231-00c9-450c-9680-e89490547400" />

Each player can only have at most 10 jobs active. The player can freely activate and deactivate jobs, but deactivating a job will lose its task progress.

## Tasks

Tasks are based on advancement triggers and conditions. You can use [Misode](https://misode.github.io/advancement/) to generate these, and the [Minecraft Wiki](https://minecraft.wiki/w/Advancement_definition#List_of_triggers) may also be helpful. Note that the Minecraft wiki is for the latest version of Minecraft which may have changes since 1.21, and in Misode make sure you set the version to `1.21`.

<img width="552" alt="Misode advancement generator" src="https://github.com/user-attachments/assets/495782ce-6a53-4cff-93e8-396aa49c98cd" />


## JSON Format

Skills are defined at `data/<namespace>/rpgskills/job/<path>.json`

*Note: The comments are not valid JSON, they are only included to explain the format. A version without comments can be found at the bottom.*

```jsonc
{
  // Name of the job
  "name": "Example Job",
  
  // Cooldown in ticks, becomes active when the job is completed and prevents progress on any tasks of this job
  "cooldown_ticks": 6000,

  // How many points to give the player 
  "reward_points": 20,

  // If the skill points should be spawned as orbs instead of being given to the player instantly
  // optional, defaults to false
  "spawn_as_orbs": true,

  // A list of tasks that all need to be completed to complete this job
  "tasks": [
    {

      // arbitrary name to identify the task
      "id": "eat_pork",

      // Description of the task to perform
      "description": "Eat porkchop",

      // How many times this task must be performed
      "count": 4,

      // Advancement trigger & conditions that must occur to count for the task
      // See https://minecraft.wiki/w/Advancement_definition#List_of_triggers and https://misode.github.io/advancement/
      "trigger": "minecraft:consume_item",
      "conditions": {
        "item": {
          "items": [
            "minecraft:porkchop",
            "minecraft:cooked_porkchop"
          ]
        }
      }

    }
  ]
}
```

### Example

```jsonc
{
  "name": "Example Job",
  "cooldown_ticks": 6000,
  "reward_points": 20,
  "tasks": [
    {
      "id": "eat_pork",
      "description": "Eat porkchop",
      "count": 4,
      "trigger": "minecraft:consume_item",
      "conditions": {
        "item": {
          "items": [
            "minecraft:porkchop",
            "minecraft:cooked_porkchop"
          ]
        }
      }
    }
  ]
}
```