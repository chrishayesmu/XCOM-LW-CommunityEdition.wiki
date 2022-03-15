## Setting up your environment

### Building against Long War: Community Edition

At this time, there are no stubs to build against for Long War: Community Edition. That means that if you want to build mods for LWCE, you need to actually build LWCE itself, too. You can learn how from [the README](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition#building-lwce-locally). We promise, it's not too hard.

### Setting up your mod's folder

Once you're able to build LWCE, you can make a package for your mod. Start by making a directory structure like this:

```
MyFirstMod/
|---> Config/
|---> Localization/
|---> Src/
         |---> MyFirstMod/
                  |---> Classes/    
                           |---> MyFirstMod.uc
```

In `MyFirstMod.uc`, we're just going to put something very basic for right now; enough to compile but not enough to run in-game. Copy this into the file:

```
class MyFirstMod extends LWCEModBase;

function OnModLoaded()
{
    LogInternal("MyFirstMod loaded");
}

defaultproperties
{
    ModFriendlyName="My First Mod"
}
```

Next we're going to configure our mod with the UDK, similar to setting up LWCE above. In these instructions, `MOD_HOME` is the path to the topmost folder in the hierarchy above.

1. Create a symlink in `UDK_PATH/Development/Src` pointing to `MOD_HOME/Src`.
2. Open `UDK_PATH/UDKGame/Config/DefaultEngine.ini` in a text editor. In the section with `EditPackages`, add the line `+EditPackages=MyFirstMod` to the end of the group (it has to be after the line for LWCE or your builds will fail).
3. Create the file 