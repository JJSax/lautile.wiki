## Using the Pathfinding Portion of the Graph Library

This section will guide you through the basic steps to use the pathfinding algorithms provided by the pathfinding portion of Luatile. We'll cover how to initialize a grid, create a pathfinding instance, and retrieve the computed path.

We will be using the [Depth First Search](https://www.wikiwand.com/en/Depth-first_search) for this example, but this library also includes [Breadth First Search](https://www.wikiwand.com/en/Breadth-first_search) and [Astar](https://www.wikiwand.com/en/A*_search_algorithm).  They all work in different ways, most likely you'll want Astar.

### Step 1: Create a Grid

First, create a grid and populate it with tiles. The `Grid` class handles the creation and management of 2D grids, while `Tile` represents individual cells within the grid.

```lua
local Grid = require("luatile.init")
local Tile = require("luatile.tile")

-- Create a new grid with Tile as the default tile type, 10x10 size, and non-strict mode
local grid = Grid.new(Tile, 10, 10, false)
```

### Step 2: Initialize the Pathfinding Algorithm

You can choose any pathfinding algorithm (DFS, BFS, A*). For this example, we'll use DFS (Depth-First Search).

```lua
local DFS = require("luatile.dfs")

-- Select a starting tile
local startTile = grid(1, 1) -- Assuming (1, 1) is within the grid bounds

-- Initialize the DFS pathfinding algorithm with the grid and the starting tile
local dfs = DFS.new(grid, startTile)
```

### Step 3: Set Callbacks as Desired

You can define what happens as the algorithm finds deadends or when it explores a tile.  These default to a blank function.  If you don't need it to do anything, you can skip this step.

```lua
function dfs:markDeadEnd(tile)
	tile.deadend = true
end

function dfs:exploreTile(tile)
	tile.explored = true
end
```

### Step 4: Perform Pathfinding Steps

The pathfinding process is performed step-by-step. You can execute each step individually or all together.

```lua
dfs:step() -- runs a single step through the grid

dfs:run() -- runs until it either finds the target, or runs out of tiles to explore.
```

### Step 5: Retrieve the Path

Once the pathfinding algorithm completes, you can retrieve the computed path using the `path` property. This path represents the sequence of tiles from the start tile to the destination.

```lua
-- Retrieve the path found by DFS
local path = dfs.path

-- Check if the path was successfully found
if path then
	for _, tile in ipairs(path) do
		print("Tile at: ", tile.x, tile.y)
	end
else
	print("No path found.")
end
```

### Important Methods and Properties

- `dfs:step()`: Performs a single step of the DFS algorithm.
- `dfs:run()`: Performs the DFS algorithm until pathing completes.
- `dfs.complete`: A boolean indicating whether the pathfinding is complete.
- `dfs.path`: A table containing the sequence of tiles representing the found path.

### Full Example

Here's a complete example that ties everything together:

```lua
local Grid = require("luatile.init")
local Tile = require("luatile.tile")
local DFS = require("luatile.dfs")

-- Create a new grid
local grid = Grid.new(Tile, 10, 10, false)

-- Select a starting tile
local startTile = grid(1, 1) -- Assuming (1, 1) is within the grid bounds

-- Initialize the DFS pathfinding algorithm
local dfs = DFS.new(grid, startTile)

-- Define callbacks
function dfs:markDeadEnd(tile)
	tile.deadend = true
end

function dfs:exploreTile(tile)
	tile.explored = true
end

-- Perform pathfinding steps
dfs:run()

-- Retrieve the path found by DFS
local path = dfs.path

-- Check if the path was successfully found
if path then
	for _, tile in ipairs(path) do
		print("Tile at: ", tile.x, tile.y)
	end
else
	print("No path found.")
end
```

This example demonstrates how to set up a grid, initialize a DFS pathfinding instance, execute the algorithm step-by-step, and retrieve the final path. The same approach can be applied to other pathfinding algorithms like BFS or Astar by replacing `DFS` with the corresponding class.