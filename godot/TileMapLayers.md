# TileMapLayer

The old interface, `TileMap` is deprecated, use one or more `TileMapLayer`s instead.

[TileMapLayers](https://docs.godotengine.org/en/4.3/classes/class_tilemaplayer.html) let you paint tiles on a grid.

They each support a single set of tiles and a single painting layer, use multiple TileMapLayers for multiple layers.

From the bottom up, you need:
  1. An image/spritesheet containing images of tiles.
  1. An Asset (with an .import).
  1. A Texture, referring to the Asset.
  1. An Atlas, which controls how the Texture is divided up into tiles.
  1. A TileSet, which specifies Tile Size, Terrains, and layers for physics, navigation, rendering (lighting), and custom data (scripting).
      TileSet also designates tiles from the atlas, and applies 
  1. The TileMap, which allows you to paint Tiles on it, and doees the rendering, etc.

## Tutorials

- [How to Use the New TileMap in Godot 4](https://www.youtube.com/watch?v=tQSL2scuqeU) Good/quick/efficient tutorial that covers the basic workflow to get started in the Godot UI, as well as overview of major features.
- [In Depth TILEMAP Tutorial for Godot 4.3+](https://www.youtube.com/watch?v=ZutpG0_CYrQ) A slower but more in depth/step by step tutorial that covers most of the same topics.

## Methods and properties

Set `collision_enabled = true` if the tilemap will interact with physics sytem.
Set `navigation_enabled = true` if the tilemap will interact with the navigation system.

The TileSet is `tile_set` property.

**Note**: `RID` stands for Resource ID...if you're delving into methods that use it, you're probably deep into Godot internals and should head back and find a better way to accomplish what you want.

### Manually getting and setting tile data

All use `map` coords as Vector2i()s, use `local_to_map()` and `map_to_local()` to convert.

- `set_cell()`: Sets an individual tile, uses map coords
- `get_cell()`: Gets an individual tile, uses map coords
- `erase_cell()`: Erase cell
- `clear()`: Erase all cells
- `get_pattern()` and `set_patter()`: Used to "stamp" patterns/blocks of cells?
- `get_used_cells()`: all cells with a Tile on them

### Tilemap coordinates to "local" coords

When working with TileMap functions, coordinates are given as tile locations, independent of the "outside".

- [`local_to_map()`](https://docs.godotengine.org/en/4.3/classes/class_tilemaplayer.html#class-tilemaplayer-method-local-to-map) converts from "local" coordinate system (eg, "inside" the Node that contains the TileMapLayer) to the TileMap's coordinate system.
    **Note**: Use `Node2D.to_local` first if you start with global coordinates.
- [`map_to_local()`](https://docs.godotengine.org/en/4.3/classes/class_tilemaplayer.html#class-tilemaplayer-method-map-to-local) converts from the TileMap's system to the containing node's. Gives you the center of the tile.

The function used to be named differently:
  - `world_to_map()` is now `local_to_map()`
  - `map_to_world()` is now `map_to_local()`

Lots of old examples using the old function names.

## TileSet

A [TileSet]() is a set of tiles available for "painting" on the TileMapLayer. Each TileMapLayer needs a TileSet to function. Tile are usually from an Atlas, but scene-based tiles are supported.

### Methods and properties

- `tile_size`: Vector2i, size of each tile in pixels/units
- `tile_shape`: Usually square, but isometric and hexagons are supported!

### Terrains

Used to automatilly pick the right tile based on surrounding tiles - eg, show "wall edge" at the edge of a wall, "wall middle" in the middle".

### Physics and navigation

In the TileSet, you paint regions on the tiles for physics and navigation interactions, as well as custom data elements. Kind of a pain.

## Examples

### Find all tiles with a particular custom data value set

The `terrain` TileMapLayer has a custom data layer, with at least one tile setting the `SpecialZone` string to `"portal"`. To find it, loop through all the used cells (those with tiles), get their TileData, and look for the `SpecialZone` value, if any.

```
@onready var terrain: TileMapLayer = get_node("Level/Foreground")

func find_portal_tiles() -> Array:
    var portal_tiles = []

    for cell in terrain.get_used_cells():
        var tile_data: TileData = terrain.get_cell_tile_data(cell)
        if tile_data:
            if tile_data.get_custom_data("SpecialZone") == "portal":
                portal_tiles.append(cell)

    return portal_tiles
```

### Place a new node at a given tile's position

`portal` is in TileMap coordinates, use `map_to_local()` to give the local position when placing it in the current scene.

```
func spawn_zombie() -> void:
    var portal = zombi_portals.pick_random()
    var zombi = ZombiScene.instantiate()

    add_child(zombi)
    zombi.position = terrain.map_to_local(portal)
    zombi.gravity_enabled = true

    zombis.append(zombi)
```
