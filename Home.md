Welcome to the LoadOrder wiki!

Loading the game with LOM enabled will automatically sort mods in a deterministic manner (independent of sub order) that will put harmony first.
This default load order solves load-order related bugs and minimizes the loading speed for most cases.

# Requirements:

 - Patch loader
 - Harmony
 - (required for tool only) [.NET Desktop Runtime 3.1+](https://dotnet.microsoft.com/download/dotnet/3.1/runtime) : choose "Run Desktop Apps"

# Tool

Tool is located at `ModFolder\Tool\LoadOrderTool.exe`.

### Notes:
- tool is not necessary if you just want to load the game using harmony-first order. this happens automatically without the tool.
- you might need to run CS once with LOM mod enabled so that the paths are cached. This also caches name/description/tags/author for all mods/assets.
- follow [these instructions](https://github.com/kianzarrin/LoadOrder/wiki/skip-paradox-launcher) to hide popups

### Features:
- exclude mod/assets (they will not appear in CS content manager). this is like Unsubbing from mod/assets without that need to resub later.
- enable/disable mods (much faster than doing it in CS content manager :) ).
- set load order manually (just change the number in the index/order column).
- export/import your settings to profiles. (profiles can be shared between ppl)
- mass subscribe to missing Workshop items.
- launcher that can go directly to game/editor.
- right-click on item to go to folder/WS-page.
- ...


