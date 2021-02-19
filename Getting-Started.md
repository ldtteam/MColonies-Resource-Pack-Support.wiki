# Getting Started
Once you have installed any necessary software, your first steps should be obtaining the base textures for whichever version of Minecraft you are creating a pack for.

The easiest way to do this is to go to [MCVersions.net](https://mcversions.net/) and download a copy of the client JAR for your version. It is important to get the right version, as file names and folder paths have changes a few times - especially in Minecraft 1.13 onwards.

Once you have your JAR file downloaded, extract it. Right clicking and selecting "Extract Here" will give you a folder containing various files and folders - the only one you need will be the "assets" folder.
For Vanilla Minecraft, you will have something like this:
```
client folder
    - assets
    - com
    - data
    - META-INF
    - net
    a whole bunch of .class files
```

Delete everything except for the `assets` folder.

Inside of the assets folder are two more folders - `minecraft` and `realms`. Feel free to delete the `realms` folder as well, unless you intend to reskin the Realms interface files.

Now, inside of the remaining `minecraft` folder is a further set of folders - 

[[https://github.com/ldtteam/MColonies-Resource-Pack-Support/blob/master/WikiContent/GettingStarted_1.png|Directories]]

Delete everything except for the `blockstates`, `models` and `textures` folders.

You may wish to discard addition folders and files - I, for example, delete the `colormap`, `effect`, and `font` folders from the `textures` subfolder each time I extract a fresh copy of the Vanilla Minecraft textures.

Great! You now have everything you need to get started - and you also have a basic idea of how to extract textures and most models from any Minecraft mod, following these steps.

