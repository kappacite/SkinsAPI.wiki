## Get a player skin

You can get a player skin in 2 forms.
 * A Skin Object
 * A Property Object

And there is 2 methods for this:

1. ```SkinsManager#getPlayerSkinAsProperty``` gives you a Property object 

2. ```SkinsManager#getPlayerSkin``` gives you a Skin object.

You can also get the **initiale player skin**, this is the skin with the player got connected without any modification.

 * ```SkinsManager#getPlayerInitialeSkin``` gives you the initiale player skin.

## Set a player skin

You can set a player skin with a **Skin object**.

There is 2 methods for it:
 1. ```SkinsManager#setPlayerSkin(Player player, Skin skin)```

 2. ```SkinsManager#setPlayerSkin(Player player, Skin skin, boolean updateSelf)```

If true, the ```updateSelf``` parameter will self-refresh the player skin so the targeted player will see his skin got changed.

If you call the method without the ```updateSelf``` parameter, the parameter is by default ```true```

## Reset player skin

The ```reset player skin``` methods are here for re-set the **initiale player skin**.

There is also 2 methods for it:

 1. ```SkinsManager#resetPlayerSkin(Player player)```

 2. ```SkinsManager#resetPlayerSkin(Player player, boolean updateSelf)```

The ```updateSelf``` works the same as in the **setSkin** section.

## Mojang & Image skin

You can set a player with an image skin or with a Mojang account.

**Before set a player skin with mojang/image skin you need to load it!**

You can load a mojang/image skin with those methods:

 * ```SkinsManager#loadMojangSkin(String player)```
 * ```SkinsManager#loadImageSkin(File image)```

Those methods are run **asynchronously** for limit the thread block.

After you have loaded your mojang/image skin, you get it with:
 * ```SkinsManager#getMojangSkin(String player)```
 * ```SkinsManager#getImageSkin(File image)```

And apply it with the setSkins methods.

**If you don't load the skin before get it, it will throw an SkinNotLoadedException!**
