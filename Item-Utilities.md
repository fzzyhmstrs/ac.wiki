API for creating magical scepter items, registering loot providers, and more.

#### Scepters
&nbsp;&nbsp;&nbsp;&nbsp;Abstract items for the creation of magical wands that can store and track applied spells, cast spells, have mana bars and mana costs, and so on. The baseline item for augment-based spell-casting.
#### Mod Loot 
&nbsp;&nbsp;&nbsp;&nbsp;Interface for registering a loot provider to the Loot Registry (see below). A tweak on the Fabric loot registering system.
#### Acceptable Item Stacks
&nbsp;&nbsp;&nbsp;&nbsp;Static methods for matching applicable items in various conditions. useful in REI.
#### Custom Flavor Item
&nbsp;&nbsp;&nbsp;&nbsp;Adds the specified flavor text to the tooltip of the item.
#### Mana Item
&nbsp;&nbsp;&nbsp;&nbsp;Interface for creating an object that uses "mana" instead of regular damage.