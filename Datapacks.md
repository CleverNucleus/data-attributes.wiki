### Structure

Data Attributes works using Minecraft's data resource system. The file hierarchy for this is `data/namespace/attributes/`. Where `namespace` is either the default `minecraft` or any given modid. By default, nothing exists in this directory, as all json data is optional. However, a fully populated directory contains `entity_types.json`, `functions.json`, `properties.json` and `overrides/` (which is a folder).

```
data
└ <namespace>
    └ attributes
        ├ overrides
        |   ├ attribute_name.json
        |   └ ...
        |
        ├ entity_types.json
        ├ functions.json
        └ properties.json
```

Before creating a datapack with Data Attributes, or using Data Attributes as a mod dependency, please familiarise yourself with [Overrides](https://github.com/CleverNucleus/DataAttributes/wiki/Overrides), [Entity Types](https://github.com/CleverNucleus/DataAttributes/wiki/Entity-Types), [Attribute Functions](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Functions) and [Attribute Properties](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Properties).

### Reverting Melee Crit Behaviour to Vanilla
PlayerEx subtly changes Minecraft's melee crit to be chanced based, instead of on-jump. Furthermore, melee crit damage is also changed to be attribute based, instead of a flat x1.5. This behaviour can be reverted with a datapack - this section covers how to do this.

#### Step 1 - File-Folder Structure.
You need to create the following file-folder structure:
```
anything.zip
├ pack.mcmeta
└ data
    └ playerex
        └ attributes
            ├ entity_types.json
            ├ modifiers.json
            ├ functions.json
            └ properties.json
```

#### Step 2 - pack.mcmeta.
Your `pack.mcmeta` file needs the following json code:

```
{
    "pack": {
        "pack_format": 8,
        "description": [
            {
                "text": "ExamplePack",
                "color":"gold"
            },
            {
                "text": "\nCleverNucleus/PlayerEx",
                "color":"yellow"
            }
        ]
    }
}
```

#### Step 3 - entity_types.json.
Your `entity_types.json` file needs the following json code:
