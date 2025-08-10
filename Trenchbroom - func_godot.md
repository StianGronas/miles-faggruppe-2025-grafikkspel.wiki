# Setup
See this youtube tutorial: https://www.youtube.com/watch?v=_FFYBkMka60&t=1s

1. Download Trenchbroom - https://github.com/TrenchBroom/TrenchBroom/releases/tag/v2025.3
2. Download func_godot - https://github.com/func-godot/func_godot_plugin **(Code -> Download ZIP)**
3. Open Godot, create a project, create a 3D scene
4. Extract the `addons` folder to the root of your project.
   - ALTERNATIVE INSTALL: Go to AssetLib in Godot - go online - search for func_godot -> Download -> Install
5. Go to Project -> Project Settings -> Plugins -> Enable the FuncGodot plugin! 
6. For steps 6-x also see this tutorial: https://www.youtube.com/watch?v=_FFYBkMka60. Double-click on the `addons/func_godot/func_godot_local_config.tres` file
7. Fill out the func_godot config:
   1. `Fgd Output Folder` & `Trenchbroom Game Config Folder`: the Trechbroom output. Open TrenchBroom -> New map -> Open preferences -> Folder icon at the bottom of the games list -> copy path (ex. on Windows: `C:\Users\<user>\AppData\Roaming\TrenchBroom\games`)
   2. Add "your game" name to the end of the paths in 1 - ex. "mygame" so it looks like this: `C:\Users\stian\AppData\Roaming\TrenchBroom\games\mygame`
   3. Set `Map Editor Game Path` to your godot project path (root)
   4. Set `Game Path Models Folder` to anything ex. `trenchbroom\models` on Windows
   5. Click `Export func_godot settings` This exports it locally to your godot user profile, need to redo this per machine
8. Right click `res://` -> Create new resource -> find `TrenchBroomGameConfig` -> name it `trenchbroom_config.tres`
9. Edit `Game Name` in the config to your game name above (ex. "mygame")
10. Create new resource -> find `FuncGodotFGDFile` -> name it `my_fgd.tres`
11. Edit FGD -> Fgd Name to your game name (ex. "mygame")
12. Click on Base Fgd Files and add element, -> arrow -> Quick Load -> enable addons -> select `func_godot_fgd.tres`
13. Click Export File (ignore error)
14. Double click your trenchbroom_config.tres file and drag the `my_fgd.tres` file to the **Fgd File** field
15. Click Export File
---
Trenchbroom:
1. Open TrenchBroom and the game should be at the bottom now when clicking New map...
2. Create a new folder in your Godot project (ex. maps) and save the map in your Godot project (ex. `res://maps`)
3. Inside the maps folder, add a `autosave` folder and add a `.gdignore` file to ignore trenchbroom autosave files
4. Add a new node under your root 3d node: FuncGodotMap
5. Under **Local Map File** add your map in the maps folder, and then click Build under 
6. Click arrow on **Maps Settings** and make a new **FuncGodotMapSettings**
---
Textures

See https://www.youtube.com/watch?v=5Pvok-AyHzo
1. Add folders: `assets/textures` and then `special` and `world` inside the textures folder
2. Select the FuncGodotMap node, under map settings set Base Texture Dir to `res://assets/textures`
3. Set Entity Fgd to `my_fgd.tres`
4. Add textures to the world folder (ex. these https://kenney.nl/assets/prototype-textures)
5. In TrenchBroom -> View -> Preferences -> select your godot game -> Set game path to your godot project