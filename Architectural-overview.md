Long War: Community Edition is a very ambitious project. To help keep it maintainable, it's important to understand and follow the architecture that has been planned for it. Before understanding *that*, you have to know a little bit about XCOM's internals.

## XCOM and the Unreal Engine

XCOM: Enemy Within is built using Unreal Engine 3. Specifically, it was built with UDK version 8916, as was determined years ago by [wghost](https://github.com/wghost), a prolific modder and tools author. LWCE is also built with UDK version 8916, for maximum compatibility.

XCOM can be broadly split into the **tactical game**, **strategy game**, and **shell**. These are three separate Unreal packages (UPKs), and they are loaded and built in the order just enumerated. There are two major consequences of this that we're interested in:

1. The tactical game and the strategy game are, in many ways, two different games, with some glue in the middle to make them work together<sup><a href="#footnote-1">1</a></sup>.
2. The tactical game cannot access any classes which are declared in the strategy game.

When we talk about a "game" in UE3, what we're generally referring to is the `GameInfo` class. XCOM has classes called `XComTacticalGame`, `XComHeadquartersGame`, and `XComShell`, which are the `GameInfo` types for the tactical, strategy, and shell games, respectively. Starting XCOM from your desktop will instantiate an `XComShell`, which is responsible for showing you the main menu; entering a mission instantiates `XComTacticalGame`; and any time you're on the strategy layer, you're running under an `XComHeadquartersGame`.

Nearly everything happening in game occurs downstream of these `GameInfo` classes. Take `XComHeadquartersGame` as an example. It instantiates an `XGStrategy` object, which is responsible for setting up nearly all aspects of the player's base - facilities, research trees, soldiers, etc. Clearly, if we can take over a `GameInfo` object, we would have a lot of power to change things.

## Hijacking XCOM with LWCE

Traditional modding techniques involve **bytecode modification**. Using tools such as [UPKUtils](https://www.nexusmods.com/xcom/mods/448), you can extract the bytecode for a function, modify it, and re-insert it into the game UPKs. This is powerful, but very annoying to work with, and it does not play nice with multiple mods that want to work with the same function. There are also some limits to that power; you can't add completely new fields or functions to classes, for example.

By combining bytecode modification with the info we've learned above regarding `GameInfo` classes, we can see an approach that is utilized heavily in LWCE:

1. Identify where various `GameInfo` classes are instantiated.
2. Use bytecode modification to replace the built-in classes with ones belonging to LWCE.
3. In our classes, replace any important objects with our own versions which subclass the originals.

Notice that we only have a single step involving bytecode modification, and in only a few places - in fact for XCOM, it's only one place! From that single modification, we insert all of our own `GameInfo` classes, and take near-total control of the object hierarchy. From that point on, we're just writing UnrealScript, the same as if we were on the team at Firaxis ourselves.

## Extending our control

Note that we said we have *near*-total control of the object hierarchy. The solution above works extremely well on the strategy layer, but only moderately well on the tactical layer. The reason is because the tactical layer makes much more extensive use of [native classes](https://docs.unrealengine.com/udk/Three/UnrealScriptClasses.html#Class%20Specifiers). UE3's native classes are partially or fully written in C++, and are baked into the game's `exe` file, not the UPKs. 

---
### Footnotes

<span name="footnote-1">1</span>: If you're interested in why this might be, check out Polygon's article [The Making of XCOM's Jake Solomon](https://www.polygon.com/features/2013/1/31/3928710/making-of-xcoms-jake-solomon-firaxis-sid-meier) for a glimpse of the development process.