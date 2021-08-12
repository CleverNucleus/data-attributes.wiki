Apart from [attribute functions](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Functions), the second thing added to entity attributes are attribute properties. Properties, in this context, are simply extra bits of information that can be appended to an attribute. These extra bits of information are structured as a map (a set of entries containing a key-value pair, for the illiterate among you).

#### Example 1
Say we have our examplemod, and we want to assign a `rarity` value to each attribute that would range from 0.0 to 1.0. We go to the directory `data/examplemod/attributes/` and create the json file `properties.json`. Inside we add the following:

```
{
    "values": {
        "minecraft:generic.max_health": {
            "rarity": 0.5
        },
        "minecraft:generic.armor": {
            "rarity": 0.6
        },
        etc...
    }
}
```

Where `etc...` would be the rest of the attributes. Here we are adding the `rarity` property to the some Max Health and Armor and assigning each property a relevant value. 