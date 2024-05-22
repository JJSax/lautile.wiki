Tile is the default class for [Grid](https://github.com/JJSax/lautile/wiki/Grid).

Each tile holds a reference to the grid it's part of, along with its x/y coordinates.

Included functions are:
#### getNeighbors() 
Returns nodes that are non-diagonally adjacent in a 2D grid lattice.

#### getDiagonalNeighbors() 
Similar to the above but returns only diagonal neighbors.

#### getAllNeighbors() 
Returns all adjacent nodes.

These are designed to provide neighbors for what I suspect is the most common use.  These can be overwritten with your implementation if needed. 

```lua
local Grid = require("luatile.init")
Local Tile = require("luatile.tile")

local tile = setmetatable({}, {__index = lt})
tile.__index = tile

function tile:getNeighbors()
	return {} -- Return all the neighbors you like.
end
```