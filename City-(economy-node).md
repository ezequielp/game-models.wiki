A city is represented as a node in the graph on which the economy runs (trade, production, etc.).

A well defined city has the following attributes (think of it as a RPG character)

* inventory
* stats
* skills

## Inventory
The inventory defines the amount of _tradeables_ (working name) the city has. Tradeables that exist in the economy and are not specified in the city inventory are assumed to be zero.

## Stats
The stats of a city define its behavior in relation with properties of the economy. There is an example in [[Trade-Markov-chain]].

## Skills
The skills of a city define what the city can do in relation to the economy (what it produces, what it destroys, etc.). Skills tries to generalize the idea of _infrastructure_. a city with the skill "Granary" might produce grains. a scity with the skill "Grassland" might be able to sustain livestock and produce Hay.