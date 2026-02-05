An example datapack has been set up with the files & directories you'll likely want to modify as well as schema configurations for VSCode & IntelliJ IDEA at [ThePotatoArchivist/rpgskills-example-datapack](https://github.com/ThePotatoArchivist/rpgskills-example-datapack). Feel free to copy or fork it. You likely want to change the license and rename anything that says "example".

An example of a large fleshed out datapack can be found at [ThePotatoArchivist/rpg-server-datapack/winter-datapack](https://github.com/ThePotatoArchivist/rpg-server-datapack/tree/winter-datapack).

Since there will be many files that could potentially have loading errors, [Datapack Error Viewer](https://modrinth.com/mod/datapack-error-viewer) may be helpful.

## Schemas

The repository includes JSON schemas in [assets/schemas](https://github.com/ThePotatoArchivist/RPGSkills/tree/main/assets/schemas) for all the types of datapack files the mod adds. They will ensure your syntax is correct, although they cannot verify that the entries are spelled correctly and exist. You can configure your IDE to use those schemas when editing the relevant files.

Because of the number of different advancement triggers, job triggers and conditions are not covered by the schema. It is recommended to use Misode and reference the Minecraft wiki for those, see [[Job]] for more information.