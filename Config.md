[WIP]

The config file is located at `config/rpgskills.json` and will be automatically created on first run.

## Skill Point Limits

### `skill_points_chunk`

An integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs naturally spawned in each chunk.

Default: 7

### `skill_points_spawner`

An integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs spawned from each spawner.

Default: 20

### `skill_points_structure`

A map of structure tag name to integer ≥0 specifying the maximum number of skill points each player can harvest by killing mobs spawned in each structure in that tag.

Default:  
`rpgskills:skill/mid`: 30  
`rpgskills:skill/hard`: 50  
`rpgskills:skill/boss`: 80  

## Skill Point Drops

`#