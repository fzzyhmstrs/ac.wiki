### This page provides an overview of building and using a SyncedConfig system
Some Important Notes:
* This config system is generalized in this API for use in multiple mods. There are several steps that can be shortcut if this system is adapted for a specific mod.
* This framework is built in Kotlin. There are certain features of Kotlin that are heavily utilized in this system, namely _reified types_ and _inline methods_. Adapting for java would require a rethinking of these features.
* This config system currently doesn't support in-game GUIs, and works off simple data types in classes laid out for use with GSON.

#### The Amethyst Core SyncedConfig
All config classes wishing to use the AC config system must start by implementing the `SyncedConfig` interface defined in the `SyncedConfigHelper`. This interface adds three methods used in synchronizing configurations:
* `readFromServer`
* `writeToClient`
* `initConfig`

```Kotlin
//Kotlin
object MyConfig: SyncedConfigHelper.SyncedConfig{

    override fun initConfig(){
        TODO()
    }

    override fun writeToClient(buf: PacketByteBuf){
        TODO()
    }

    override fun readFromServer(buf: PacketByteBuf){
        TODO()
    }

}
```

The first two are called internally during synchronization. The third is provided for convenience to remind the user that they need to initialize the configuration.

**SyncedConfigHelper**: [https://github.com/fzzyhmstrs/ac/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_core/coding_util/SyncedConfigHelper.kt](https://github.com/fzzyhmstrs/ac/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_core/coding_util/SyncedConfigHelper.kt)

#### Config Class
The synced config needs to store it's data somewhere. This is accomplished with an instance of an internal config class. The `SyncedConfigHelper` `readOrCreate` methods are based on GSON, so it's important to lay out your class in a way that GSON can serialize and deserialize. Amethyst Imbuement has several involved examples of these classes. Below is a simple example of a class that GSON can work with:

_Note: It's important to have the default values here. These are the values the default .json file is built with, and they serve as fallback values if something goes wrong while reading a file._
```kotlin
//Kotlin
class Entities{
    var entityLifespan: Int = 2400
    var entityHealth: Double = 20.0
    var entityDamage: Float = 3.0f
    var entityDefault: String = "green"
}
```

```java
//Java
public static class Entities{
    int entityLifespan = 2400
    double entityHealth = 20.0
    float entityDamage = 3.0f
    String entityDefault = "green"
}
```

**Amethyst Imbuement Config Example**: [https://github.com/fzzyhmstrs/ai/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_imbuement/config/AiConfig.kt](https://github.com/fzzyhmstrs/ai/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_imbuement/config/AiConfig.kt)

#### Creating a Config Class Instance
To actually store and access configuration-specific information, an instance of the config class needs to be created and stored. The way I have typically implmented this is with a separate `var` and `init` setup. The helper method `readOrCreate` is important here. This method actually reads from a stored .json file in the config folders, or creates that file based on the default values stored in the config class.

_Note: The only **required** parameters to use `readOrCreate` are `file: String`, which is the filename, and `configClass: () -> T`, which is a supplier of a config class instance. However, it's strongly recommended to use `base: String`, which is where you can define the subfolder your config will go into. Otherwise, the config .json will be saved in the "amethyst_core" folder. It is common to use the mod id for the subfolder name._

```Kotlin
//Kotlin
object MyConfig: SyncedConfigHelper.SyncedConfig{

    var entities: Entities

    init{
        entities = readOrCreate("entities_v0.json", base = MY_MOD_ID) { Entities() }
    }

    override fun initConfig(){
        TODO()
    }

    override fun writeToClient(buf: PacketByteBuf){
        TODO()
    }

    override fun readFromServer(buf: PacketByteBuf){
        TODO()
    }

    class Entities{
        var entityLifespan: Int = 2400
        var entityHealth: Double = 20.0
        var entityDamage: Float = 3.0f
        var entityDefault: String = "green"
    }

}
```

#### Implementing the SyncedConfig Methods
The actual synchronization tasks need to be added by the user. There is no default implementation in the background etc. The typical approach taken uses GSON to automagically read and write to a string that can be transmitted by the provided `PacketByteBuf`. This isn't an implementation requirement, however. Whatever works for you and a `PacketByteBuf` is ok.

**`initConfig`**

An important step that so far hasn't been discussed is registering the config. This can be conveniently handled in the `initConfig` method, seving the dual purpose of initializing the config class fields, and registering the config with AC for synchronization activities. To register the config, simply call `SyncedConfigRegistry.registerConfig`.

**`writeToClient`**

This method is called on the server side to prepare the packet for sending to the client. It's job is to fill in the `PacketByteBuf` with the information stored within the server's configurations. See the Amethyst Imbuement example above for a typical implementation, and see below for the basic impl of this wiki example.

**`readFromServer`**

This method is called on the client side to sync it's config classes with the information sent by the server. It reads back the information stored in the `PacketByteBuf` above. See Amethyst Imbuement and below for examples.

```Kotlin
//Kotlin
object MyConfig: SyncedConfigHelper.SyncedConfig{

    var entities: Entities

    init{
        entities = readOrCreate("entities_v0.json", base = MY_MOD_ID) { Entities() }
    }

    override fun initConfig(){
        SyncedConfigRegistry.registerConfig(MY_MOD_ID, this)
    }

    override fun writeToClient(buf: PacketByteBuf){
        val gson = GsonBuilder().create() //note this gson is made separately from the one provided by SyncedConfigHelper, to avoid all the extra bytes in pretty printing
        buf.writeString(gson.toJson(entities))
    }

    override fun readFromServer(buf: PacketByteBuf){
        entities = gson.fromJson(buf.readString(), Entities::class.java) //this utilizes a GSON instance provided by the SyncedConfigHelper
    }

    class Entities{
        var entityLifespan: Int = 2400
        var entityHealth: Double = 20.0
        var entityDamage: Float = 3.0f
        var entityDefault: String = "green"
    }

}
```

**SyncedConfigRegistry**: [https://github.com/fzzyhmstrs/ac/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_core/registry/SyncedConfigRegistry.kt](https://github.com/fzzyhmstrs/ac/blob/master/src/main/kotlin/me/fzzyhmstrs/amethyst_core/registry/SyncedConfigRegistry.kt)

#### Using the configuration system.
Using this system is as simple as calling the values within when appropriate, in place of using hardcoded values. For example, the `Entities` calss used in the example defines basic values like health and damage. When instantiating the custom entity referred to by this class, call the values from this config. Amethyst Imbuement has an Entities config that is used in this manner. Check out the link below to see more. For this example, lets say you were making a `DefaultAttributeContainer.Builder` as is typically needed with all custom living entities, and are setting the max health:

**Without Config:**
```Kotlin
//Kotlin
companion object {
    fun createEntityAttributes(): DefaultAttributeContainer.Builder {
        return createMobAttributes().add(EntityAttributes.GENERIC_MAX_HEALTH, 20.0)
    }
}
```

**With Config:**
```Kotlin
//Kotlin
companion object {

    private val baseMaxHealth = MyConfig.entities.entityHealth

    fun createEntityAttributes(): DefaultAttributeContainer.Builder {
        return createMobAttributes().add(EntityAttributes.GENERIC_MAX_HEALTH, baseMaxHealth)
    }
}
```

UnhallowedEntity Example: [https://github.com/fzzyhmstrs/ai/blob/a6e3edc7a17fb25d64f0e9d6a739d98a2f4b7063/src/main/kotlin/me/fzzyhmstrs/amethyst_imbuement/entity/UnhallowedEntity.kt#L56](https://github.com/fzzyhmstrs/ai/blob/a6e3edc7a17fb25d64f0e9d6a739d98a2f4b7063/src/main/kotlin/me/fzzyhmstrs/amethyst_imbuement/entity/UnhallowedEntity.kt#L56)
