# Player Raid Tool
A lua script used to afk and watch if player joins, then notifies with join links and such.

Copy and paste this into your lua environment to load the script:
```lua
local TryGet = game.HttpGet or game.HttpGetAsync or nil
assert(TryGet, "No Http GET function found. This script is unavailable for your lua environment.")
loadstring(TryGet(game, "https://raw.githubusercontent.com/CatOnEdge/PlayerRaidTool/refs/heads/main/main.lua", true))()
```
It will print out an error if your lua environment can't run loadstring from a GitHub.
