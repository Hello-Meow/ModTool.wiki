Modtool consists of a number of managed plugins.

- **ModTool** includes the functionality for finding and loading mods
- **ModTool.Editor** includes the functionality for creating the exporter package
- **ModTool.Exporting.Editor** includes the functionality for exporting mods. This plugin is inactive in the game project
- **ModTool.Shared** includes all functionality that is shared between the game, mods and the exporter
- **ModTool.Shared.Editor** includes all functionality that is shared between the exporter and the game for the Unity editor
- **ModTool.Interface** includes functionality that mods can use to interface with the game

The expected structure is as follows:

```
Assets/ModTool
 ModTool.dll
 ModTool.Shared.dll
 ModTool.Interface.dll

Assets/ModTool/Editor
 ModTool.Editor.dll
 ModTool.Shared.Editor.dll
 ModTool.Exporting.Editor.dll
```
The ModTool folder can be placed anywhere in a project's Assets folder.
The projects are configured to copy the plugins to the right locations in the Example projects post build.