# How it works

Long War: Community Edition doesn't actually do very much to enable content modding. The only significant change in LWCE is modifying the game exe to enable compiling new materials at runtime. Aside from that, the only trick is [setting up the UDK] in such a way that content you create matches the general structure of content that shipped with XCOM: Enemy Unknown.

## Tricking UE3

UE3 content is split into **Unreal Package** files, or UPKs. At a high level, each UPK describes which objects it *imports*, which it *exports*, and the contents of its exports. For example, `Helmet_Kevlar0_SF.upk` is a simple UPK file that contains a helmet cosmetic. That cosmetic consists of a `SkeletalMesh`, a `Texture2D`, a `Material`, and several other things. All of those classes just listed are defined in `Engine.upk`, so the imports section of `Helmet_Kevlar0_SF.upk` will include entries for `Engine.SkeletalMesh`, `Engine.Texture2D`, etc. 

The crucial trick is that, when a package says it imports `Engine.SkeletalMesh`, the only information it includes is that name. If you were to swap out `Engine.upk` with a completely different UPK, which also defined a class called `SkeletalMesh`, the import would still work. The engine has no way of differentiating whether this is the exact UPK it was expecting or not, but the names match, so good enough.

Of course, the import is only half the journey.