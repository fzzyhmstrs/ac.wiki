#### TODO

### Lineage
Modifiers act via "Lineage" rather than "Level", as enchantments do. When a Modifier is provided with a Descendant, it will gain a Lineage. Modifiers pass from "oldest to youngest" in their lineage. If two modifiers of the same age are added to a stack they pass to the "next in line". 

For example, if you have the following modifiers in a lineage:
* `Lesser Example` (oldest)
* `Example` (old)
* `Greater Example` (middle aged)
* `Mythic Example` (younger)
* `Legendary Example` (youngest)

If you have an `ItemStack` that is modified with `Lesser Example`, and you add another Instance of `Lesser Example` (or any other modifier in the lineage), the stack will now be modified with `Example`. Adding another instance of the Example Lineage will yield `Greater Example`, and so on.

This is similar to the enchantment leveling system, but operates additively instead of multiplicatively. A level 5 enchantment is sixteen copies of a level 1 enchantment combined together, while 'Legendary Example' would be 4 instances of the Example lineage. Keep this in mind for balancing purposes, as it is in theory much easier to achieve 'Legendary example' via combination than a level 5 enchantment.