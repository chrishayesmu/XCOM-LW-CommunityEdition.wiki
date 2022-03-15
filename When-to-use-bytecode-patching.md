The short answer to the question "when should I use bytecode patching?" is very simple: **as rarely as possible**. If you can do something without bytecode modification, you almost certainly should. This page goes over a few of the cases where you can't, and what to do in those cases.

## Why not bytecode patch everything?

Being able to change the bytecode is great, but it has a few downsides:

1. **Its power is limited.** We can't introduce new entries to the UPK name table; no new classes, fields, functions, or even local variables. That results in all kinds of hacks where unrelated variables wind up getting used just to have a place to store things. Debugging gets much harder when you can't even be sure if a variable is being used for its intended purpose or not.
2. **It's hard to maintain.** No one wants to read bytecode, so you have to maintain a copy of the source that the bytecode was generated from. That source can easily get out of sync with the actual patch. Even if they stay in sync, someone debugging an issue still has to *verify* they're in sync.
3. **It's slow to install.** Each new bytecode patch makes LWCE take longer to install. That's annoying for players, but it's especially bad for developers who might be uninstalling and re-installing LWCE multiple times a day.
4. **It conflicts easily.** It would be great for us if every single mod ran on LWCE and we didn't have to worry about bytecode conflicts, but that's not the case. There are a lot of excellent mods out there that use bytecode manipulation. The more we use it, the more likely someone installs one of those mods alongside LWCE and finds their game crashing.


## When bytecode patching is needed

**Irreplaceable classes:** The most-used technique in LWCE is to find the location where an actor is spawned, and replace that spawn call with one referencing a LWCE-equivalent class. Unfortunately, some actors are spawned from native code, and just *finding* all of those places is difficult, let alone replacing them with UnrealScript versions. If we want to modify a function in that class, we're force to use bytecode modification.

## When bytecode patching is tempting (but don't do it!)

**Large class hierarchies:** Sometimes we have a situation where we want to override a function in a base class, but it has lots of child classes. Look at this hierarchy, for example:

```
UIMissionControl_AlertBase
|---> UIMissionControl_AbductionSelection
|---> UIMissionControl_AlertWithMultipleButtons
         |---> UIMissionControl_AlienBaseAlert
         |---> UIMissionControl_ExaltAlert
         |---> UIMissionControl_ExaltSelection
         |---> UIMissionControl_ProjectCompleteAlert
         |---> UIMissionControl_TerrorAlert
         |---> UIMissionControl_UFOAlert
|---> UIMissionControl_CountryPanicAlert
|---> UIMissionControl_DropshipArrivedAlert
|---> UIMissionControl_SatelliteDownAlert
|---> UIMissionControl_SecretPactAlert
```

If we want to change a function in `UIMissionControl_AlertBase`, we have to subclass all of these, and replace all of the points where those subclasses are used. This is annoying, but still much more maintainable than doing bytecode modification. Read about [extensions and generators](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Extension-classes-and-generator-macros) to ease the pain of this process.

## How to use bytecode patching