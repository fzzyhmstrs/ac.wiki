# Welcome to the *Amethyst Core* library wiki! 

*Amethyst Core* is a magic-mod-themed functional library that provides tools for making spells, wands, modifiable entities and items, and much more! This libraries primary function is to power the *Amethyst Imbuement* mod series, but there is plenty for other mods to utilize, or you can even create an entire Magic Mod of your own with *Amethyst Imbuement* compatibility!

## Library Categories
### Coding Utilities
*Amethyst Core* provides some useful generic mod coding helpers.
* **Dustbin**: A lightweight "dirty" system for automatically applying desired updates when certain tracked data changes.
* **Per-Level Values**: A series of data classes for various primitives (int, float, etc) that output scaling values based on the "level" input. Can also be added together.
* **Augment Datapoint**: A data class for storing attributes of a spell and passing that information around/registering it. Stores things like cooldown, mana cost, etc.
* **Persistent Effect Helper**: A framework for creating effects that persist over time (lightning that strikes in an area for X seconds, for example).
* **Player-tracking particles**: A system for locating and creating particles at a certain position in the Players FOV. Can be used for simulating water "dripping" off of the end of an item, for example.
* **Synced Configs**: API for creating and updating a server-client synced config and config ReadMe system.

### Entity Utilities
Methods for creating modifiable projectiles and other entities.
* **Missile Entity**: A generic missile projectile that can be modified both with Modifiers (see below) and in render color. Useful for making various magical projectiles.
* **Modifiable Entity Interface**: Allows an entity to pair with an AugmentEffect instance (see modifiers below) that allows it's attributes to be dynamically altered based on various conditions.

### Item Utilities
API for creating magical scepter items, registering loot providers, and more.
* **Scepters**: Abstract items for the creation of magical wands that can store and track applied spells, cast spells, have mana bars and mana costs, and so on. The baseline item for augment-based spell-casting.
* **Mod Loot**: Interface for registering a loot provider to the Loot Registry (see below). A tweak on the Fabric loot registering system.
* **Acceptable Item Stacks**: Static methods for matching applicable items in various conditions. useful in REI.
* **Custom Flavor Item**: Adds the specified flavor text to the tooltip of the item.
* **Mana Item**: Interface for creating an object that uses "mana" instead of regular damage.

### Modifier Framework
* TODO

### NBT Utilities
Simple NBT functions
* **Nbt**: A simple utility for working with NBT.
* **NbtKeys**: A series of keys used for various NBT tags. Read the guide to determine proper usage safety.

### Raycaster System
A series of methods for specific types of object searching.
* **Abitrary search box raycasting**: Method for checking entity collision against an arbitrarily aligned box (rather than Minecraft only searching with grid-aligned boxes.
* **Server-side searching**: Functions for collision searching on the server.

### Registries
A set of useful registries
* **Event Registry**: Registry for tick-related events.
* **Item Model Registry**: Registry for adding custom models to items depending on render view (Minecrafts trident or spyglass for examples).
* **Loot Registry**: Register abstractModLoots here.
* **Modifier registry**: Registry for Modifiers (see above). 
* **Synced Config Registry**: Register SyncedConfigs (see above) to automatically sync your configuration options between servers and clients.

### Scepter Utilities (Magic Utils)
Primary utility for creation of magic spells and wands. 
* **Base Scepter Augments**: open classes for creation of spells, including a set of basic category spells (Summoning an entity, for example)
* **Type Interfaces**: Methodless interfaces that can be used for organizing/type checking spells.
* **Lore Tiers**: Enum for categorizing spells by their rarity/power level.
* **Scepter Helper**: Broad set of helper functions for making scepters work.
* **Scepter Tool Material**: Extended Tool Material that provides mana regen rate and tiers for scepters.
* **Spell Types**: Enum for categorizing spells into schools of magic.

### Trinket Utilities
API for creating augment-based trinkets.
* **Augment Damage Interface**: Utilities for damaging and using items in a safe way (without breaking them).
* **Base Trinket Augments**: Generic equipment enchantments that have a variety of available "effect" functions.
* **Augment Tasks Interface**: Interface for working with the trinket augments, allowing items objects to activate the effect functions as needed.