#### TODO
### Introduction
The Modifier system is an alternative/addition to the vanilla Enchantment system. Rather than magical enhancements, they operate like a permanent item affix. For example, a sword might craft as "Rusty" or "Jagged" with various effects inherent in those modifiers, but could still be enchanted and disenchanted separately with Sharpness or Smite.

Vanilla Enchantments have some defining features:
1. They act via levels. These levels are achieved in a 2^X fashion.
2. Except for a couple damage methods, they operate externally. Separate code is written elsewhere that defines each enchantments functionality.
3. They have built-in limits and tiers for determining when and how to add them.
4. They can be removed in various ways.

Modifiers take a different approach:
1. They act via _Lineage_. See below for details; basically they are arranged in a family tree and pass from one "family member" to the next.
2. They operate internally. Functionality is stored in the modifier and called from outside in. 
3. Modifiers can compile into one unit, and then can be acted on at a single point of contact in a consistent and generic way.
4. Like enchantments, there are systems for limiting their applicability.
5. Modifiers are designed to persist. A Grindstone will not remove Modifiers, for example.

### Basics
So you want to implement a modifier. Great! My first recommendation is to look through _Amethyst Cores_ builtin implementation, the `AugmentModifier` system. Maybe that's what you were looking for, or maybe you are building a magical system compatible with _Amethyst Imbuement_. In that case, done! Use that system. Otherwise there are a few basic steps needed to set up your own system:
1. Decide what you want your Modifier to affect! `AugmentModifier` affects a Scepter Item, but it could be about any item imaginable. We are going to need to implement an item that interfaces with your modifiers in some way. This might be via `use` or `postHit`, or maybe based on `tick`.
2. Decide what modifications and effects your Modifiers will include. The abstract modifier carries no effects of it's own. This can be anything from a damage value to status effects to custom Functions or Consumers and beyond.
3. Extend `AbstractModifier` with your Modifier class. We'll build it out below.
4. Extend `AbstractModifierHelper` in your own Object/Static class. More on that below.
5. Once implemented, register some instances of your new Modifier system with `Modifier Registry` for use in-game!

For the purposes of this Wiki, we will discuss a theoretical `Potion Stick`, that can be modified to grant various potion effects at varying strengths and durations when used.

### Lineage
Modifiers act via "Lineage" rather than "Level", as enchantments do. When a Modifier is provided with a Descendant, it will gain a Lineage. Modifiers pass from "oldest to youngest" in their lineage. If two modifiers of the same age are added to a stack they pass to the "next in line". 

For example, if you have the following modifiers in a lineage:
* `Lesser Example` (oldest)
* `Example` (old)
* `Greater Example` (middle aged)
* `Mythic Example` (younger)
* `Legendary Example` (youngest)

If you have an `ItemStack` that is modified with `Lesser Example`, and you add another Instance of `Lesser Example` (or any other modifier in the lineage), the stack will now be modified with `Example`. Adding another instance of the Example Lineage will yield `Greater Example`, and so on.

This is similar to the enchantment leveling system, but operates additively instead of exponentially. A level 5 enchantment is sixteen copies of a level 1 enchantment combined together, while 'Legendary Example' would be 4 instances of the Example lineage. Keep this in mind for balancing purposes, as it is in theory much easier to achieve 'Legendary example' via combination than a level 5 enchantment.

The below is an example from _Amethyst Core_ itself. Note how each "older"/"lesser" version calls the next higher version as its descendant. This lineage is `LESSER_ATTUNED` -> `ATTUNED` -> `GREATER_ATTUNED`

```
val GREATER_ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"greater_attuned"), cooldownModifier = -22.5)
val ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"attuned"), cooldownModifier = -15.0).withDescendant(GREATER_ATTUNED)
val LESSER_ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"lesser_attuned"), cooldownModifier = -7.5).withDescendant(ATTUNED)
```