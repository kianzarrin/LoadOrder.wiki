Welcome to the LoadOrder wiki!

Loading the game with LOM enabled will automatically sort mods in a deterministic manner (independent of sub order) that will put harmony first.
This default load order solves load-order related bugs and minimizes the loading speed for most cases.

# Requirements:

 - Patch loader
 - Harmony
 - [.netcore3.1+ runtime](https://dotnet.microsoft.com/download) (for tool only)

# Tool

Tool is located at `ModFolder\Tool\LoadOrderTool.exe`.

**Note: **tool is not necessary if you just want to load the game using harmony-first order. this happens automatically without the tool.

**Note: **you might need to run CS once with LOM mod enabled so that the paths are cached. This also caches name/description/tags/author for all mods/assets.

**Note: ** follow [these instructions](https://github.com/kianzarrin/LoadOrder/wiki/skip-paradox-launcher) to hide popups

The tool has the following features:
- exclude mod/assets (they will not appear in CS content manager). this is like Unsubbing from mod/assets without that need to resub later.
- enable/disable mods (much faster than doing it in CS content manager :) ).
- set load order manually (just change the number in the index/order column).
- export/import your settings to profiles.
- launcher that can go directly to game/editor.
- ...


