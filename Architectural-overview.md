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

<table>
  <thead>
    <tr>
      <td align="left">
        :memo: If you're not interested in dealing with native classes, or your focus is mostly on the strategy game, feel free to skip ahead.
      </td>
    </tr>
  </thead>
</table>

Note that we said we have *near*-total control of the object hierarchy. The solution above works extremely well on the strategy layer, but only moderately well on the tactical layer. The reason is because the tactical layer makes much more extensive use of [native classes](https://docs.unrealengine.com/udk/Three/UnrealScriptClasses.html#Class%20Specifiers). UE3's native classes are partially or fully written in C++, and are baked into the game's `exe` file, not the UPKs. 

### Working with native classes

Native classes have a few rules that we need to understand for LWCE.

1. Individual functions in native classes can be non-native or native. The non-native ones are in the UPK; native ones are in the `exe`. 
2. LWCE cannot add new native classes.
3. LWCE **can** subclass existing native classes, though we cannot write any native code.
4. LWCE **can** override functions declared `native` with new versions that are non-native, but things get weird.

Like many environments, UE3 supports dynamic dispatch using [**virtual tables**](https://en.wikipedia.org/wiki/Virtual_method_table) or **vtables**. Each virtual function (meaning overridable; in UE's case, not `final` or `static`) in a class has an entry in the vtable. If a child class overrides that function, the corresponding vtable entry is updated to point to the child function. Otherwise, it still points at the original function.

Where things get tricky is that UE has both native and non-native vtables. Native vtables are used when one native function calls another. In any other case, the non-native vtable is used. **LWCE cannot modify native vtables in any way.** 

For a concrete example, let's look at `XGUnitNativeBase`. This has a native function called `AddWeaponAbilities` that we would like to override, in order to use our own custom weapon struct. We can see that `AddWeaponAbilities` is called in two different places in UnrealScript, but harder to see is that it is *also* called from a native function, `XGUnitNativeBase.BuildAbilities`. If we simply override `XGUnitNativeBase.AddWeaponAbilities` in a subclass, what we'll see is that the two UnrealScript locations call our new version successfully, but the native one does not. The native vtable still points to the original native function! Our override effectively doesn't exist within native code.

With our inability to modify the native vtable, and the fact that any native-to-native call will use that vtable, we only have one path forward. If we really want to override `AddWeaponAbilities`, we need to find every native function that calls it, and rewrite them in UnrealScript so they use the non-native vtable. But even that isn't enough - we have to do this recursively, climbing the call hierarchy at each step until we finally break out of the native code and back into UnrealScript.

This probably sounds like an extremely painful and laborious process. Let us assure you, it is. Don't do it unless you really, truly need to.

---
### Footnotes

<span name="footnote-1">1</span>: If you're interested in why this might be, check out Polygon's article [The Making of XCOM's Jake Solomon](https://www.polygon.com/features/2013/1/31/3928710/making-of-xcoms-jake-solomon-firaxis-sid-meier) for a glimpse of the development process.