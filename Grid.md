# Luatile Module Documentation

This module provides a grid system where each node is represented by a tile. Below, you will find detailed information on the structure and functionality of the `Luatile` module.

## Class: Grid

This is the main portion of this library. It offers methods to interact with the grid and its tiles, including creating, deleting, and retrieving tiles.

### Properties

- `tiles`: The collection of nodes.
- `defaultTile`: The default tile to use.  When none is specified, it uses the default [tile](https://github.com/JJSax/lautile/wiki/Tile)
- `tileList`: A list of all tiles. Used internally.
- `strict`: Whether new cell creations can happen.
- `_VERSION`: The version of the Grid class.

### Methods

#### `Grid.__call(self, x, y)`

Retrieves the tile at the specified coordinates or creates a new one if it doesn't exist (unless strict mode is enabled).
**Returns:**
- `LTTile`: The tile at the specified coordinates.
- `boolean`: `true` if the tile already existed, `false` otherwise.

#### `Grid.new(tile, width, height, strict)`

Creates a new grid with the specified dimensions and properties.

**Parameters:**
- `tile` (`LTTile?`): The default tile to use. Leave nil to use premade tile.
- `width` (`number?`): The width of the grid.
- `height` (`number?`): The height of the grid.
- `strict` (`boolean?`): Whether new cell creations are allowed.

**Returns:**
- `Grid`: A new instance of the Grid class.

#### `Grid:deleteTile(x, y)`

Deletes the tile at the specified coordinates. Only works if strict mode is not enabled.

**Parameters:**
- `x` (`number`): The x-coordinate.
- `y` (`number`): The y-coordinate.

#### `Grid:isValidCell(x, y)`

Checks if the cell at the specified coordinates is valid.

**Parameters:**
- `x` (`number`): The x-coordinate.
- `y` (`number`): The y-coordinate (optional).

**Returns:**
- `table|nil`: The tile if it exists, otherwise nil.

#### `Grid:getAdjacent(x, y, diagonals)`

Gets the adjacent tiles to the specified coordinates.

**Parameters:**
- `x` (`number`): The x-coordinate.
- `y` (`number`): The y-coordinate.
- `diagonals` (`boolean`): Whether to include diagonal tiles.

**Returns:**
- `table`: A list of adjacent tiles.

#### `Grid:iterate()`

Returns an iterator over all tiles in the grid.

**Returns:**
- `function`: An iterator function yielding each tile and its coordinates.

#### `Grid:iterateAdjacent(x, y, diagonals)`

Returns an iterator over the adjacent tiles to the specified coordinates.

**Parameters:**
- `x` (`number`): The x-coordinate.
- `y` (`number`): The y-coordinate.
- `diagonals` (`boolean`): Whether to include diagonal tiles.

**Returns:**
- `function`: An iterator function yielding each adjacent tile and its coordinates.

#### `Grid:unpack(tile)`

Unpacks the coordinates of a tile.

**Parameters:**
- `tile` (`LTTile`): The tile to unpack.

**Returns:**
- `number`: The x-coordinate.
- `number`: The y-coordinate.

#### `Grid:getRandomLocation()`

Gets a random location from the grid.

**Returns:**
- `number`: The x-coordinate.
- `number`: The y-coordinate.

#### `Grid:getRandomCell()`

Gets a random cell from the grid.

**Returns:**
- `LTTile`: A random tile from the grid.

## Example Usage

```lua
local Grid = require("luatile.init")
local Tile = require("luatile.tile")

local myGrid = Grid.new(Tile, 10, 10, false)
local tile, exists = myGrid(5, 5)
print(tile, exists) -- Output the tile and whether it already existed

local adjacentTiles = myGrid:getAdjacent(5, 5, true)
for _, adjTile in ipairs(adjacentTiles) do -- alternatively could use myGrid:iterateAdjacent
    print(adjTile)
end

for tile, x, y in myGrid:iterate() do
    print(x, y, tile)
end
```

This documentation provides an overview of the Luatile module's Grid class, its properties, methods, and example usage to help you get started with creating and managing a grid of tiles.