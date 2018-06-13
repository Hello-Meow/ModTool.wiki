# Creating an exporter

The Mod Exporter is the package modders will use to export their assets and code, so they can be used as Mods in your game.

## Creating the Mod Exporter package

The package will be automatically generated and included in the game's directory when you build the game in Unity. It can also be created at any time by using the ModTool menu.

![Imgur](https://i.imgur.com/TVsScMn.png)

The package will be named "productName Mod Tools.unitypackage".

![Imgur](https://i.imgur.com/WW1IH1E.png)

Unity can only use Components in interdependent assemblies when all of the assemblies are placed in the same folder. Because of this, ModTool will move all API assemblies to the ModTool folder before creating the exporter.