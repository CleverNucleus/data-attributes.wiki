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

#### How it works
There are some things that should be noted about attribute functions:
 - _"added to"_ refers to any change in the _value_ of said attribute. 
 - _"attribute"_ in this context refers to _attribute instances_, which contain the current and base value of their attribute.
 - Therefore, a change in the value of an attribute instance implies the addition or removal of an entity attribute modifier.
   - Entity attribute modifiers are an object containing a UUID, a name, a value and an operation (ADDITION, MULTIPLY_BASE or MULTIPLY_TOTAL).

In the above example, when an attribute modifier is applied to constitution, an attribute modifier is also applied to max health. This is not necessarily intuitive, and involves some behind-the-scenes action.

Lets say an attribute modifier of the ADDITION type with a value of 4.0 is applied to constitution. An attribute modifier of the ADDITION type with a value of 4.0 will also be applied to max health - furthermore, it will have the same UUID and name. Because it has the same UUID, modders should think carefully about how they apply their attribute modifiers (i.e. use different UUID's for different attribute instances); just because modifiers carry a unique id, that does not mean that they are unique _globally_, it only means that they are unique _locally_ to a given attribute instance. 

So far so good. An entity exists with 4 constitution. What if we apply another modifier to constitution? This modifier will have another UUID, name, a value of 0.5 and be of the MULTIPLY_TOTAL type. Once applied, our entity will have a constitution of 6. How does this affect our max health? 

You could be forgiven for thinking that our max health is also increased by 50%. Instead, the following happens:

A new attribute modifier is created, containing the same UUID, the same name, but it has a value of 2 and is of the ADDITION type. This is applied to our max health. Note that the _value_ of the attribute modifier is equal to the _difference_ in original and current values of constitution (from 4 to 6, giving a difference of 2). This differences is _added_ to max health, and a similar order of events occurs for MULTIPLY_BASE. 

The important points to take away from this wall of text are:
 - Attribute modifiers resulting from attribute functions will _always_ be of the ADDITION type (this means that +30% Constitution would not necessarily mean +30% Max Health).
 - Upon the removal of modifiers, all modifiers applied as a result of attribute functions are removed as well.
 - Modifiers are _slightly_ more dynamic; referencing the above scenario, if we increased our value of constitution from 4 to 8, our +50% would increase the amount added to 4, giving us a total value of 12. Likewise, this would increase the amount added to max health (from +2 to +4).

