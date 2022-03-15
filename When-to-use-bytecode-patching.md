The short answer to the question "when should I use bytecode patching?" is very simple: **as rarely as possible**. If you can do something without bytecode modification, you almost certainly should. This page goes over a few of the cases where you can't, and what to do in those cases.

## When bytecode patching is needed

**Irreplaceable classes:** The most-used technique in LWCE is to find the location where an actor is spawned, and replace that spawn call with one referencing a LWCE-equivalent class. Unfortunately, some actors are spawned from native code, and just *finding* all of those places is difficult, let alone replacing them with UnrealScript versions. If we want to modify a function in that class, we're force to use bytecode modification.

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


## How to use bytecode patching