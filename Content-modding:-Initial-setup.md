This page covers some of the tools you will need to begin adding new content to Long War: Community Edition.

# Prerequisites

You will need:

* The Unreal Development Kit (or UDK), version 8916, obtainable [here](https://www.nexusmods.com/xcom/mods/485)
* Copies of `LongWarCommunityEdition.upk` and `XComGame.u`, from the release tagged [udk-content-latest](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/releases/tag/udk-content-latest)
* (If adding meshes) Modeling software, such as [Blender](https://www.blender.org/) or [3ds Max](https://www.autodesk.com/products/3ds-max/overview)
  * Your modeling software must be able to export in the FBX2012 binary format. Newer versions of Blender don't support this, but there's a (paid) addon called [Better Fbx Importer & Exporter](https://blendermarket.com/products/better-fbx-importer--exporter) which can do the job.

# READ THIS: If you are modding both scripts and content

At this time, we have figured out how to set up the UDK to build scripts in a way that's compatible with XCOM, and we have figured out how to build content that's compatible with XCOM. What we **don't** know how to do yet is set up a UDK that can do both at the same time. Because both methods rely on `XComGame.u`, and the `XComGame.u` that's used for each purpose is significantly different, you can't do both at once.

The recommended solution is to have two installations of Unreal Editor 3, one set up for content modding, and one for scripts. This is cumbersome and somewhat confusing at times, but it's the best we've found yet. (You could also keep one installation and switch its setup as-needed, if you prefer.)

If anyone finds a way to unify these, please [let us know](https://github.com/chrishayesmu/XCOM-LW-CommunityEdition/issues).

# Setting up the Unreal Editor

It takes only a few steps to set up your UDK to load the XCOM classes. All paths below are within the folder where you installed the UDK.

1. Move the downloaded `LongWarCommunityEdition.upk` to `UDKGame/Content`.
2. Move the downloaded `XComGame.u` to `UDKGame/Script`.
3. Open `UDKGame/Config/DefaultEngine.ini` in any text editor. 
4. Locate the section beginning with `[UnrealEd.EditorEngine]`. Underneath should be several lines starting with `+EditPackages=..`. Add a new line to the bottom of these, containing `+EditPackages=XComGame`.

This sets up the editor, but you have to run it correctly. Within your UDK install folder, find `Binaries/Win32/UDK.exe`. Create a shortcut pointing to this exe. Edit the shortcut, and after the Target path, add `editor`. For example, if your exe is located at `C:\Unreal Editor 3\Binaries\Win32\UDK.exe`, then your shortcut's Target field should be `"C:\Unreal Editor 3\Binaries\Win32\UDK.exe" editor`.

You will need to use this shortcut every time to open the editor. Test out your shortcut now. If your setup is successful, you should see the `LongWarCommunityEdition` package within the Content Browser, like so (you won't have all of the others from this screenshot):

![Screenshot of the UDK's Content Browser window, showing LongWarCommunityEdition is present](https://user-images.githubusercontent.com/2101113/169749910-e3905a36-a01d-44ab-b31d-9d000ebdea19.png)

If you switch your window from the Content Browser to Actor Classes, you can deselect all checkboxes there and search for "XCom", and you should see something like this:

![Screenshot of the UDK's Actor Classes window, showing a number of XCOM-specific classes](https://user-images.githubusercontent.com/2101113/169750094-7f874704-f01c-450f-892b-0eaddf4a9cf3.png)


