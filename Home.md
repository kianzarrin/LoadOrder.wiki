Welcome to the LoadOrder wiki!

Loading the game with LOM enabled will automatically sort mods in a deterministic manner (independent of sub order) that will put harmony first.
This default load order solves load-order related bugs and minimizes the loading speed for most cases.

# Requirements:

 - Patch loader
 - Harmony

# command line options:

command-line options are case-sensitive. it's recommended to put them last.
```
-noAssets: does not load any custom assets including local assets.
-phased: Depth-first-load. load mods in a phased manner: load dlls -> GetExportedTypes -> Instantiate UserMods -> OnEnable (each phase is performed for all mods before moving to the next phase). this can help to solve load order issues.
-poke: Breadth-first-load. Poke mods to find out load order issues.
-sman: Ignore CS completely and go straight into Subscription manager.

#### Auto launch:
-newGame => start a random new game (good for testing new mods on empty maps if you are too lazy to type map name)
--newGame=mapName => load a game from this map
--newGame="Path\To\Map.crp" => load  game from this file
-game/--game= is same as -newGame/--newGame

-loadSave or -continuelastsave =>  continue last save
--loadSave="Path\To\Save.crp" => load game this file
--loadSave=savedName => load this save
-save/--save= is same as -loadSave --loadSave=

-LHT (left hand drive)
-editor => asset editor.
```

# Tool

Tool is located at `ModFolder\Tool\LoadOrderTool.exe`.

Note: tool not necessary if you just want to load the game using harmony-first order. this happens automatically without the tool.

Note: you might need to run CS once with LOM mod enabled so that the paths are cached. This also caches name/description/tags/author for all mods/assets.

The tool has the following features:
- exclude mod/assets (they will not appear in CS content manager). this is like Unsubbing from mod/assets without that need to resub later.
- enable/disable mods (much faster than doing it in CS content manager :) ).
- set load order manually (just change the number in the index/order column).
- export/import your settings to profiles.
- ...

**Important Information to fix several loading issues regarding to More Vehicles Mod**

ATM More Vehicles mod causes several issues if loaded after various other mods. If you have issues loading your game it might help to do the following:

1. * Click _Sort by Harmony_ button
2. * Change _More Vehicles_ mod ID to **1**
3. * Change _Node Controller_ mod ID to **2**
4. * Change _Traffic Manager President Edition_ mod ID to **3**
5. * Click _Save to game_
6. * Start game as usual

