### Structure
#### 1.17.x and 1.18.x

Data Attributes works using Minecraft's data system. The file hierarchy for this is: `data/namespace/attributes/`. Where `namespace` is either the default `minecraft` or any given modid. By default, nothing exists in this directory, as all json data is optional. However, a fully populated directory contains `entity_types.json`, `functions.json`, `properties.json` and `overrides/` (which is a folder).


Before embarking on creating a datapack with Data Attributes, or using Data Attributes as a mod dependency, please familiarise yourself with [Overrides](https://github.com/CleverNucleus/DataAttributes/wiki/Overrides), [Entity Types](https://github.com/CleverNucleus/DataAttributes/wiki/Entity-Types), [Attribute Functions](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Functions) and [Attribute Properties](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Properties).