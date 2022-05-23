# WARNING! Contents subject to change!

All of this was written for an earlier mod loading system, before we learned how to load mods in a style similar to XCOM 2. It is therefore highly subject to change, as we will be rewriting the mod framework to better work with the new mod loading system.

## Setting up your environment

You will need UDK version 8916, conveniently available from [the Nexus](https://www.nexusmods.com/xcom/mods/485). Do not use any other version.

### Building against Long War: Community Edition

At this time, there are no stubs to build against for Long War: Community Edition. That means that if you want to build mods for LWCE, you need to actually build LWCE itself, too. You can learn how from [the README](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition#building-lwce-locally). We promise, it's not too hard.

### Setting up your mod's folder

Once you're able to build LWCE, you can make a package for your mod. Start by making a directory structure like this:

```
MyFirstMod/
|---> Config/
|---> Content/
|---> Localization/
|---> Src/
         |---> MyFirstMod/
                  |---> Classes/    
                           |---> MyMod.uc
```

In `MyMod.uc`, we're just going to put something very basic for right now; enough to compile but not enough to run in-game. Copy this into the file:

```
class MyMod extends LWCEModBase;

function OnModLoaded()
{
    LogInternal("MyMod loaded");
}

defaultproperties
{
    ModFriendlyName="My Mod"
}
```

### Building with the UDK

Next we're going to configure our mod with the UDK, similar to setting up LWCE above. In these instructions, `MOD_HOME` is the path to the topmost folder in the hierarchy above.

1. Create a symlink in `UDK_PATH/Development/Src` pointing to `MOD_HOME/Src`.
2. Open `UDK_PATH/UDKGame/Config/DefaultEngine.ini` in a text editor. In the section with `EditPackages`, add the line `+EditPackages=MyFirstMod` to the end of the group (it has to be after the line for LWCE or your builds will fail).
3. Run `UDK_PATH/Binaries/Win32/UDK.exe make` and verify that the build succeeds.

If your build succeeded, then in `UDK_PATH/UDKGame/Script`, you will see a file called `MyFirstMod.u`.

### Connecting your mod to the game

<table>
  <thead>
    <tr>
      <td align="left">
        :memo: If you're planning on contributing to Long War: Community Edition, when you reach step #2 below, please delete the .ini file symlink and use a local .ini file instead. Otherwise you may accidentally send a pull request that has your personal mod list in it.
      </td>
    </tr>
  </thead>
</table>

Like with LWCE, we're going to use symlinks to simplify the process of testing our mod. Since we don't have any config or localization files yet, this is pretty easy.

1. Create a symlink in `XCOM_PATH/XEW/XComGame/CookedPCConsole` pointing to `UDK_PATH/UDKGame/Script/MyFirstMod.u`.
2. In `XCOM_PATH/XEW/XComGame/Config`, open the file `DefaultLWCEMods.ini` and add the line `arrModClasses="MyFirstMod.MyMod"`. 

### Trying it in-game

If you try to run the game right now, you'll see an error in the game logs that looks like this:

>XComLongWarCommunityEdition: LWCEModLoader: ERROR, mod's ID range is not valid and this mod will not be enabled!

We skipped a setup step when creating `MyMod.uc`. You will need an [ID range](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Choosing-an-ID-range-for-your-mod#generating-your-id-range), something every mod is required to register at startup. Follow the linked steps to generate one, then open `MyMod.uc` and change the `defaultproperties` block to look like this:

```
defaultproperties
{
    ModFriendlyName="My Mod"
    ModIDRange=(MinInclusive=GoGenerateARange, MaxInclusive=DoNotCopyThis)
}
```

Build again, and your mod should now load successfully - though of course you aren't actually doing anything yet. Head on over to [Modding 102](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/wiki/Modding-102) to add some behavior to your new mod.