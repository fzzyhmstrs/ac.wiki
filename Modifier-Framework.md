## Introduction
The Modifier system is a parallel alternative to the vanilla Enchantment system. Modifiers operate like permanent item affixes. For example, a sword might craft as "Rusty" or "Jagged" or "Gleaming" with various effects inherent in each of those modifiers, but could still be enchanted and disenchanted separately with Sharpness or Smite.

Vanilla Enchantments have some defining features:
1. They act via levels. These levels are achieved in a 2^X fashion.
2. Except for a couple damage methods, they operate externally. Separate code is written elsewhere that defines each enchantments functionality.
3. They have built-in limits and tiers for determining when and how to add them.
4. They can be removed in various ways.

Modifiers take a different approach:
1. They act via _Lineage_. See below for details; basically they are arranged in a family tree and pass from one "family member" to the next.
2. They operate internally. Functionality is stored in the modifier and called from outside in. 
3. Modifiers compile into one unit, and then can be acted on at a single point of contact in a consistent manner.
4. Like enchantments, there are systems for limiting their application.
5. Modifiers are designed to persist. A Grindstone will not remove Modifiers, for example.


***
### Basics
So you want to implement a modifier. Great! My first recommendation is to look through the _Amethyst Core_ built-in implementation, the `AugmentModifier` system. Maybe that's what you were looking for, or maybe you are building a magical system compatible with _Amethyst Imbuement_. In that case, done! Use that system. Otherwise there are a few basic steps needed to set up your own system:
1. Decide what modifications and effects your Modifiers will include. The abstract modifier carries no effects of it's own. This can be anything from a damage value to status effects to custom Functions or Consumers and beyond.
2. Extend `AbstractModifier` with your Modifier class. We'll build it out below.
3. Extend `AbstractModifierHelper` in your own Object/Static class. More on that below.
4. Decide what you want your Modifier to affect! `AugmentModifier` affects a Scepter Item, but it could be about any item imaginable. We are going to need to implement an item that interfaces with your modifiers in some way. This might be via `use` or `postHit`, or maybe based on `tick`.
5. Once implemented, register some instances of your new Modifier system with `Modifier Registry` for use in-game!
6. Implement a method for adding modifiers to your item.

For the purposes of this Wiki, we will discuss a theoretical `Potion Stick`, that can be modified to grant various potion effects at varying strengths and durations when used.

***
### Tutorial
_Note: All code examples below are written in Kotlin_

_The concepts in this tutorial are available for use without permission. If you want to actually implement a mod based on this idea, be my guest! I might even be inclined to give you a high five or hug or something._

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
Now we have some properties for storing the modification attributes we want. I've also added a simple data class that stores an "un-initialized" instance of a status effect. Minecrafts instance isn't mutable, but I want this to be mutable so I can add similar status effects together as needed before finally applying them on usage.

We need a way to actually add a status, duration, or amplifier modifier, which in this implementation will be done with a trio of simple Builder methods:
```
...
fun withStatusEffect(status: StatusEffect, duration: Int, Amplifier: Int): PotionStickModifier{
    statusEffects.add(StatusEffectContainer(status, duration, amplifier))
    return this
}

fun withDurationModifier(durationMod: Double): PotionStickModifier{
    durationModifier = durationMod
    return this
}

fun withAmplifierModifier(amplifierMod: Double): PotionStickModifier{
    amplifierModifier = amplifierMod
    return this
}
...
```
Note that the `withStatusEffect` method above does not handle multiple instances of a single StatusEffect type. Simple checking code could be added here, but it's not really needed as seen directly below.

`AbstractModifier` implements `Addable`, so we need to implement a `plus` method. We could have it do nothing, but Modifiers are intended to compile together. The `plus` method in our Modifier will stack duration and amplifier modifiers together, and collate statusEffects. See below as to why doing this is so powerful. This also is a convenient safety valve for 2+ instances of one `StatusEffect` added to one Modifier.
```
...
override fun plus(other: PotionStickModifier): PotionStickModifier{
    durationModifier += other.durationModifier
    amplifierModifier += other.amplifierModifier
    other.statusEffects.forEach{ otherEffect ->
        val itr = statusEffects.iterator()
        var hadEffect: Boolean = false
        while(itr.hasNext()){
            val thisEffect = itr.next()
            if (thisEffect.statusEffect == otherEffect.statusEffect){
                if (thisEffect.duration < otherEffect.duration){
                    thisEffect.duration = otherEffect.duration
                }
                if (thisEffect.amplifier < otherEffect.amplifier){
                    thisEffect.amplifier = otherEffect.amplifier
                }
                hadEffect = true
                break
            }
        }
        if (!hadEffect){
            statusEffects.add(it)
        }
    }
    return this
}
...
```
Bam. No need to get into the details of that, but adding two of these modifiers together now works! Importantly, it scans for matching `StatusEffect` types and combines them together into one "biggest" version of that effect, avoiding any issues having multiple instances of one Effect stacked up might cause. We have a couple more abstract functions to clean up, so let's get that out of the way:
```
...
override fun compiler(): Compiler{
    return Compiler(mutableListOf(), PotionStickModifier(BLANK_ID))
}

override fun getTranslationKey(): String{
    return "potion_stick.modifier.${modifierId}"
}
...
```
Done. See below for what the compiler is for; and getTranslationKey is no different than in vanilla Minecraft classes, returning the string used to find the lang resource location for translated Names.

That is an implemented Modifier! There are any number of other bells and whistles that can be added, but we are done with a basic implementation. The last thing we might want to do is implement an `apply` method that actually gives the stored status effects to a passed entity:
```
...
fun apply(user: LivingEntity){
    statusEffects.forEach{ effect->
        val appliedDuration = (effect.duration * (100.0 + durationModifier) / 100.0).toInt()
        val appliedAmplifier = ((effect.amplifier + 1) * (100.0 + durationModifier) / 100.0).toInt() - 1   //1 is added and removed because amplifiers start at 0, and multiplying by 0 is pointless!
        val instance = StatusEffectInstance(effect.statusEffect, appliedDuration, appliedAmplifier)
        user.addStatusEffect(instance)
    }
}
...
```

#### Implement the Modifier helper
A modifier helper class is what we will use to add, remove, check, and interact with modifiers on an `ItemStack`. Fortunately there is an abstract helper already set up that does 99% of the work for us! Because we don't have any weird stuff to do with this Modifier, our implementation is _super_ easy:
```
Object PotionStickModifierHelper: AbstractModifierHelper<PotionStickModifier>(){
    private val BLANK_MOD = PotionStickModifier(BLANK_ID)
    override val fallbackData: AbstractModifier<PotionStickModifier>.CompiledModifiers = BLANK_MOD.CompiledModifiers(listOf(), BLANK_MOD)
}
```
All we are doing here is setting up the fallback data, which is only used in case a compiled modifier isn't properly found (a blank dataset is returned in its place). That is the entire helper! All the other functionality is already set up and ready to rock.

#### Set up the Modifiable Item
Time to implement our `PotionStick`. There are all sorts of directions to take the item that won't be covered here. You could implement a cooldown system (and add cooldown as a modifiable attribute above!), you can add a durability system, etc., etc. For now, we will make a simple item that activates its modifiers every time the item is used. We can implement `Modifiable` here to give us some Modifier-based toys to play with.
```
class PotionStickItem(settings: Settings): Item(settings), Modifiable{
    override val defaultModifiers: MutableList<Identifier> = mutableListOf()

    override fun getActiveModifiers(stack: ItemStack): AbstractModifier<PotionStickModifier>.CompiledModifiers {
        return PotionStickModifierHelper.getActiveModifiers(stack)
    }

    override fun appendTooltip(
        stack: ItemStack,
        world: World?,
        tooltip: MutableList<Text>,
        context: TooltipContext
    ) {
        addModifierTooltip(stack, tooltip)    //<- this is from Modifiable. One line to get a nice comma-delimited list of the modifiers attached to your item.
    }

    override fun use(
        world: World, 
        user: PlayerEntity, 
        hand: Hand
    ): TypedActionResult<ItemStack> {
        super.use(world, user, hand)
        val stack = user.getStackInHand(hand)
        if (stack.item !is PotionStickItem) return ActionResult.PASS
        val effects = getActiveModifiers(stack)                     //<- this is a CompiledModifiers instance. It contains compiled data from every modifier added to this item. This is done within the Helper we made.
        if (effects.modifiers.isEmpty()) return ActionResult.PASS
        effects.compiledData.apply(user)                            //<- EVERY modifier attached to this stick is automagically applied in one shot!
        return ActionResult.Success
    }
```
That's a fully implemented `PotionStick` item! Of course, it will need registering and everything else that comes with adding an item to Minecraft, but coding in the modifiable functionality is that simple! A player that uses this stick will be granted every potion effect added as a Modifier. Since there currently is no cooldown, this would be very abusable. Adding a cooldown could be as simple as
```
...
user.itemCooldownManager.set(stack.item, COOLDOWN)
...
```

**Take note of the power of modifiers Compilation here.** The line is highlighted with a comment, but this is what is happening in further detail: With our extended `Helper` class, every time we add a modifier to our stick, the helper automatically compiles the new modifier with all the others attached to that stick and stores that result as a `CompiledModifiers`. This container stores an instance of `PotionStickModifier` that has used `plus` to add every attached modifier into one omni-modifier. Every status instance, the sum of the durations, and the sum of the amplifiers is stored in this one instance. Then all we have to do is call one `apply` on that compiled modifier and every effect is applied all at once. No special handling of each modifier needed.

#### Registering some Modifiers
Now that we are all set up (except for one more piece of the puzzle, below this), we can actually make some modifiers! There is a `ModifierRegistry` expressly for this purpose that we will use.

The `PotionStick` applies potion effects, so we can make a set of Modifiers that mimic some potions. Using the _Lineage_ functionality of modifiers, we can even set up some multi-tier modifiers!
```
...
val GREATER_REGENERATION = PotionEffectModifier(Identifier("potion_stick","greater_regeneration")).withStatusEffect(StatusEffects.REGENERATION, 140, 2)
val REGENERATION = PotionEffectModifier(Identifier("potion_stick","greater_regeneration")).withStatusEffect(StatusEffects.REGENERATION, 120, 1).withDescendant(GREATER_REGENERATION)
val LESSER_REGENERATION = PotionEffectModifier(Identifier("potion_stick","greater_regeneration")).withStatusEffect(StatusEffects.REGENERATION, 100, 0).withDescendant(REGENERATION)

val STRENGTH = PotionEffectModifier(Identifier("potion_stick","strength")).withStatusEffect(StatusEffects.STRENGTH, 420, 0)

val LONG_LASTING = PotionEffectModifier(Identifier("potion_stick","long_lasting")).withDurationModifier(20.0)
val HYPERBOLIC = PotionEffectModifier(Identifier("potion_stick","long_lasting")).withAmplifierModifier(69.69)

fun registerAll(){ //call this in your main Fabric `ModInitializer`
    ModifierRegistry.register(GREATER_REGENERATION)
    ModifierRegistry.register(REGENERATION)
    ModifierRegistry.register(LESSER_REGENERATION)
    ModifierRegistry.register(STRENGTH)
    ModifierRegistry.register(LONG_LASTING)
    ModifierRegistry.register(HYPERBOLIC)
}
...
```
Put this code in your Modifier Helper perhaps, for easy organization, or wherever else you'd like.

#### Final Steps
The above is a workable Modifier system (with the requisite registrations, jsons, and so on), but there is one important piece missing.... a way to actually add modifiers to a stick!

There are countless possibilities for something that can add modifiers to an item. One way might be a `Potion Bench` that allows the player to combine a set of a given potion with the stick to yield the stick modified with the corresponding Modifier. The world is your oyster in this regard. Important is the actual method for adding a modifier. The Modifier Helper we implemented above handles this for us:
```
...
val modifierToCheck = [Your Code Here]    //<- this could be a map that associates a certain StatusEffect to the corresponding Modifier... Maybe the result from some type of recipe...
if (modifierToCheck.isAcceptableItem(testStack)){
    PotionStickModifierHelper.addModifier(modifierToCheck.modifierId, testStack)   //This is it for actually adding a modifier!
}
...
```
With a bit of `ItemStack` checking and a quick call to `addModifier`, your item is modified! Modifiers are stored in NBT, so there's no need to worry about storing modifiers or anything like that. All handled in the Helper.

***
### Lineage
Modifiers act via "Lineage" rather than "Level". When a Modifier is provided with a descendant, it will gain a "Lineage". Modifiers pass from "oldest to youngest" in their lineage. If a modifier is added to a stack containing another modifier of that lineage the existing modifier will pass to the "next in line". 

For example, say you have the following modifiers in a lineage:
* `Lesser Example` (oldest)
* `Example` (old)
* `Greater Example` (middle aged)
* `Mythic Example` (younger)
* `Legendary Example` (youngest)

If you have an `ItemStack` that is modified with `Lesser Example`, and you add another Instance of `Lesser Example` (or any other modifier in the lineage), the stack will now be modified with `Example`. Adding another instance of the Example Lineage will yield `Greater Example`, and so on.

This is similar to the enchantment leveling system, but operates additively instead of exponentially. A level 5 enchantment is sixteen copies of a level 1 enchantment combined together (2^(5-1)), while 'Legendary Example' would be 4 instances of the Example lineage. Keep this in mind for balancing, as it is potentially easier to achieve 'Legendary example' via combination than a high level Enchantment, depending on addition method.

The below is an example from _Amethyst Core_ itself. Note how each "older"/"lesser" version calls the next higher version as its descendant. This lineage is `LESSER_ATTUNED` -> `ATTUNED` -> `GREATER_ATTUNED`, which the modifiers automatically generate in the background. Each modifier in this "family tree" knows its entire lineage.

```
val GREATER_ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"greater_attuned"), cooldownModifier = -22.5)
val ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"attuned"), cooldownModifier = -15.0).withDescendant(GREATER_ATTUNED)
val LESSER_ATTUNED = AugmentModifier(Identifier(AC.MOD_ID,"lesser_attuned"), cooldownModifier = -7.5).withDescendant(ATTUNED)
```