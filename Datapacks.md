### Structure
Data Attributes works using Minecraft's data system. The file hierarchy for this is: `data/namespace/attributes/`. Where `namespace` is either the default `minecraft` or any given modid. By default, nothing exists in this directory, as all json data is optional. However, a fully populated directory contains `entity_types.json`, `functions.json`, `properties.json` and `overrides/` (which is a folder).

### Overrides
All entity attributes' data can be overridden using json files. This data includes an entity attributes default, minimum and maximum values, and its translation key. For example:

#### Example 1
Minecraft's armor attribute has the following:
```
default value = 0.0
minimum value = 0.0
maximum value = 30.0
translation key = "attribute.name.generic.armor"
```
Say we want to change the maximum armor value to 100.0: we need to know the attribute's registry key, which is comprised of a `namespace` and a `path`. In this case, the registry key is `minecraft:generic.armor`. In the directory `data/minecraft/attributes/overrides/` we create a json file `generic.armor.json`. Note how the registry key's namespace matches our directory's namespace, and the registry key's path matches our file name. 

We add the following to `generic.armor.json`:

```
{
    "defaultValue": 0.0,
    "minValue": 0.0,
    "maxValue": 100.0,
    "attribute.name.generic.armor"
}
```

That's it. Now the maximum value for armor is 100. Similarly, we can use this same methodology to create a new attribute - for example:

#### Example 2
Say we have a mod with a modid `examplemod`, and we want to add the attribute `max_mana`. We create the directory `data/examplemod/attributes/overrides/` and create the json file `max_mana.json`. Inside the json file add the following: 

```
{
    "defaultValue": 0.0,
    "minValue": 0.0,
    "maxValue": 10000.0,
    "examplemod.attribute.name.max_mana"
}
```

We now have an attribute registered to the game. In our language file we can add the translation key entry like so: 
```
"examplemod.attribute.name.max_mana": "Max Mana"
```

Although our attribute is registered to the game, it won't be present on any living entity yet. The next step is to attach it to an entity's attribute container - see [Entity Types]().

### Entity Types
Every entity registered to the game has a registry key and an entity type (such as the player, which has the registry key `minecraft:player`). Every entity that is an instance of `LivingEntity` has an attribute container, which holds all the attributes attached to that entity. 