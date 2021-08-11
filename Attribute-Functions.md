Data Attributes introduces two entirely new ideas to entity attributes: functions and [properties](https://github.com/CleverNucleus/DataAttributes/wiki/Attribute-Properties). Attribute functions are best explained using examples:

#### Example 1
Say the player has the attribute constitution; and for every point added in constitution, a point is also added to max health. This would be done using an attribute function. Functions allow for an attribute to influence another attribute (or a collection of attributes), which can then also have functions. 

This is common in many games: Dota 2 has the primary attributes Strength, Dexterity and Intelligence - where strength increases the health pool, dexterity increases armor and intelligence increases mana; PoE is much the same, where strength increases maximum life, dexterity grants evasion and intelligence also increases mana. 

Attribute Functions provide this functionality to Minecraft. 

#### Example 2
Using [Example 1]() as a reference, this example shows how we might implement it. Say we have our examplemod, and we've added the attribute Constitution (see [Overrides](https://github.com/CleverNucleus/DataAttributes/wiki/Overrides)), but now we want to make it so that for every point added to constitution, a point is added to max health.

We go to the directory `data/examplemod/attributes/` where we create the json file `functions.json`. Inside this file, we add the following:

```
{
    "values": {
        "examplemod:constitution" [
            {
                "attribute": "minecraft:generic.max_health",
                "behaviour": "FLAT",
                "multiplier": 1.0
            }
        ]
    }
}
```

That's all that is needed. Now whenever a point is added to Constitution, a point is also added to Max Health.

#### Structure
There are some things that should be noted about attribute functions:
 - _"added to"_ refers to any change in the _value_ of said attribute. 
 - _"attribute"_ in this context refers to _attribute instances_, which contain the current and base value of their attribute.
 - Therefore, a change in the value of an attribute instance implies the addition or removal of an entity attribute modifier.
   - Entity attribute modifiers are an object containing TODO