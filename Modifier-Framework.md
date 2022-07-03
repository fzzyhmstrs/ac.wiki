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


***
### Basics
So you want to implement a modifier. Great! My first recommendation is to look through _Amethyst Core_s built-in implementation, the `AugmentModifier` system. Maybe that's what you were looking for, or maybe you are building a magical system compatible with _Amethyst Imbuement_. In that case, done! Use that system. Otherwise there are a few basic steps needed to set up your own system:
1. Decide what modifications and effects your Modifiers will include. The abstract modifier carries no effects of it's own. This can be anything from a damage value to status effects to custom Functions or Consumers and beyond.
2. Extend `AbstractModifier` with your Modifier class. We'll build it out below.
3. Extend `AbstractModifierHelper` in your own Object/Static class. More on that below.
4. Decide what you want your Modifier to affect! `AugmentModifier` affects a Scepter Item, but it could be about any item imaginable. We are going to need to implement an item that interfaces with your modifiers in some way. This might be via `use` or `postHit`, or maybe based on `tick`.
5. Once implemented, register some instances of your new Modifier system with `Modifier Registry` for use in-game!

For the purposes of this Wiki, we will discuss a theoretical `Potion Stick`, that can be modified to grant various potion effects at varying strengths and durations when used.*

***
### Tutorial
_Note: All code examples below are written in Kotlin_

#### Determine Modifier Attributes
The first task is deciding what modifications your Modifier is actually going to make! Our `Potion Stick` will be applying potion effects, so it makes sense that the Modifier focuses on that. Here are the things we will be modifying:
* _Status Effect Instance(s)_. This one is pretty obvious. We want to allow our modifier to apply certain potion effects when called.
* _duration_. We want to be able to modify or set the duration of the applied potion effects.
* _amplifier_. And finally we want to be able to modify the amplification that potion effects act at.

#### Implement the Modifier Type
Now that we know what our desired modifications are, we can implement a Modifier class. Lets start with the constructor, of course:
```
class PotionStickModifier(modifierId: Identifier): AbstractModifier<PotionStickModifier>(modifierId)
```
We could of course add in constructor parameters for the modifications listed above, but I like Builder Patterns, so we will implement it that way. Regardless of pattern used, we will need some properties:
```
class PotionStickModifier(modifierId: Identifier): AbstractModifier<PotionStickModifier>(modifierId){
    private val statusEffects: MutableList<StatusEffectContainer> = mutableListOf()
    private var durationModifier: Double = 0.0
    private var amplifierModifier: Double = 0.0

    private data class StatusEffectContainer(val statusEffect: StatusEffect, var duration: Int, var amplifier: Int = 0)
}
```
Now we have a 

***
### Lineage
Modifiers act via "Lineage" rather than "Level", as enchantments do. When a Modifier is provided with a Descendant, it will gain a Lineage. Modifiers pass from "oldest to youngest" in their lineage. If two modifiers of the same age are added to a stack they pass to the "next in line". 

For example, say you have the following modifiers in a lineage:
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

_*I hold no IP protections on this tutorial idea. If you want to actually implement a Mod based on this idea, be my guest! I might even be inclined to give you a kiss on the forehead/platonic display of admiration._