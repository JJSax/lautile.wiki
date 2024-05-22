# Lautile Library Wiki

Welcome to the Graph Library wiki! This wiki provides documentation for graphs modules and pathfinding library. This library is written in Lua. It includes a flexible grid structure, customizable tiles, and various pathfinding algorithms.

## Overview

This library is built around a few core components:

- **Grid**: Manages a graph of tiles and provides methods for changing and querying the grid.
- **Tile**: Represents individual cells in the grid.
- **Pathfinding**: A base class for implementing pathfinding algorithms.
- *DFS, BFS, Astar Classes*: Specific pathfinding algorithm implementations.

### Inheritance

The library uses a simple method of inheritance to allow for customizable and reusable components. Though you can require the modules directly from this library, I recommend inheriting from them instead.  This will allow you to get your graph up and running with ease.

Example
```lua
local defaultTile = require "luatile.tile"
local myTile = setmetatable({}, { __index = defaultTile }) -- inherit defaultTile's properties into myTile
myTile.__index = myTile

function myTile.new(grid, x, y)
	local self = setmetatable(defaultTile.new(grid, x, y), myTile) -- run the default new, which give the tile grid, x and y
	self.color = {0, 1, 1}
	return self
end

function myTile:newMethod(str)
	print(str)
end
```
In this example, we allow myTile to inherit from defaultTile.  This will be common in this wiki.

Alternatively, you could require directly from the library without this type of inheritance.

Example
```lua
local Tiles = require("luatile.init")
local grid = Tiles.new() -- use default

grid.name = "Nice Grid!"

function grid:label() print(self.name) end

grid:label() -- prints "Nice Grid!"
```


### Lua Language Server Annotations

To leverage the Lua Language Server for better code completion and type checking, you can mark classes and functions with annotations. Let's notate the example from earlier.

```lua
local defaultTile = require "luatile.tile"

---@class Tile : LTTile
---@field color table The color
local myTile = setmetatable({}, { __index = defaultTile }) -- inherit defaultTile's properties into myTile
myTile.__index = myTile

function myTile.new(grid, x, y)
	local self = setmetatable(defaultTile.new(grid, x, y), myTile) -- run the default new, which give the tile grid, x and y
	self.color = {0, 1, 1}
	return self
end
```

For more information about Lua Language Server, check out their [wiki](https://luals.github.io/wiki/annotations/)

## Modules

### [Grid](https://github.com/JJSax/lautile/wiki/Grid)

The `Grid` module is the foundation of this library.

```lua
tile = grid(4, 5) -- returns tile at position x=4, y=5
```

It allows the indexing of tiles via a call method.
You can pass in custom tile classes, a width and height and allow strict mode.  Learn more [here](https://github.com/JJSax/lautile/wiki/Grid)


### [Tile](https://github.com/JJSax/lautile/wiki/Tile)

The `Tile` module represents the basic unit in the grid. It includes methods for interacting with neighboring tiles:

### Pathfinding Modules

These modules implement specific pathfinding algorithms.

- [Pathfinding](https://github.com/JJSax/lautile/wiki/Pathfinding)
This module is useful if you want to implement your own pathfinding algorithm.  You can inherit from this to reduce boilerplate.
 
- dfs - This is the Depth First Search module
- bfs - This is the Breadth First Search module
- astar - This is the Astar module


This wiki serves as a high-level overview. For more detailed information and advanced usage, please refer to the module-specific pages linked above.