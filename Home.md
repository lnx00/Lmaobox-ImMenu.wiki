Welcome to the Lmaobox ImMenu wiki!

## Usage

To use the library, simply download [ImMenu.lua](https://github.com/lnx00/Lmaobox-ImMenu/blob/main/src/ImMenu.lua) and place it in your `%localappdata%` folder.
Then you're able to access it in your Lua scripts. Here's a snippet to do this:

```lua
---@type boolean, ImMenu
local menuLoaded, ImMenu = pcall(require, "ImMenu")
assert(menuLoaded, "ImMenu not found, please install it!")
assert(ImMenu.GetVersion() >= 0.66, "ImMenu version is too old, please update it!")
```