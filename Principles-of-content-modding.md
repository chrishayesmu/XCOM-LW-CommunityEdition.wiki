# How it works

Long War: Community Edition doesn't actually do very much to enable content modding. The only significant change in LWCE is modifying the game exe to enable compiling new materials at runtime. Aside from that, the only trick is [setting up the UDK](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Content-modding:-Initial-setup) in such a way that content you create matches the general structure of content that shipped with XCOM: Enemy Unknown.

## Tricking UE3

UE3 content is split into **Unreal Package** files, or UPKs. At a high level, each UPK describes which objects it *imports*, which it *exports*, and the contents of its exports. For example, `Helmet_Kevlar0_SF.upk` is a simple UPK file that contains a helmet cosmetic. That cosmetic consists of a `SkeletalMesh`, a `Texture2D`, a `Material`, and several other things. All of those classes just listed are defined in `Engine.upk`, so the imports section of `Helmet_Kevlar0_SF.upk` will include entries for `Engine.SkeletalMesh`, `Engine.Texture2D`, etc. 

The crucial trick is that, when a package says it imports `Engine.SkeletalMesh`, the only information it includes is that name. If you were to swap out `Engine.upk` with a completely different UPK, which was also named `Engine` and also defined a class called `SkeletalMesh`, the import would still work. UE3 has no way of differentiating whether this is the exact UPK it was expecting or not, but the names match, so good enough.

Of course, the import is only half the journey. Once the class is identified, the engine will deserialize the object contents to match the class definition. If the definition used in the original `Engine.upk` and the substitute don't match, some strange behavior will result, with the most likely outcome being an immediate crash-to-desktop. (Only the class fields are a factor for this; functions, states, etc aren't serialized and don't matter.)

Luckily, getting the class definitions is extremely easy when you have [decompiled the game source](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Getting-the-Long-War-source-code). This is all we've done for Long War: Community Edition - taken a few of the content classes, compiled their basic class definitions identically to XCOM, saved the result as `XComGame.u`, and loaded that into the UPK. Everything else just works.

## Making it work smoothly

Okay, the above isn't *all* we've done for LWCE. While the above technique will load content into UE3 just fine, XCOM was built with certain expectations - material names and parameters, skeletal mesh bones and sockets, etc. If you aren't following these expectations, your content may still fail to appear in the game, even though the engine is totally fine with it.

Getting past this barrier required some reverse engineering, and that process is still only done for limited cosmetics. For details, check the wiki page for the type of content you're interested in modding. If there isn't a page, well, you might be the first one to try that content type - let us know what you find.

For cosmetics where we have done this reverse engineering already, you can find the results of that in the `LongWarCommunityEdition.upk` file which you downloaded as part of the UPK setup.