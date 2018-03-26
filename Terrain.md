## Features
### High Resolution / Big(ish) Size
- Chunks (bypass Unity's mesh vertex index limitations (even if fixed in 2017.3))


### Multiple heatmaps
- Fast dynamic redraw (exept for height)
- maps
	- height (not passed by vertex color)
	- temperature	(r)
	- (vegetation	(g))
	- humidity	(b)


### LOD support
- Terrain Mesh Detail
- Surface Objects
	- dynamic -> trees (lod on mesh detail and swap to billboard)
	- static  -> grass (lod on density)
- In Editor -> No LOD (for terrain editing)
- In Game   -> Chunk LOD (powers of 2 LOD)


### Grass
- Mesh Batching
- Billboard


### Trees
- Mesh Batching if possible
- Billboard when far


### Saving -> File Format
- .eter (ecosystem terrain)

#### Basic structure
```
Header {
	formatVersion : short
	chunksCountX : int
	chunksCountZ : int
	chunkSizeX : float
	chunkSizeZ : float
	chunkQuadsCountX : short
	chunkQuadsCountZ : short
}
Chunks [
	Chunk {
		Vertices [ // Horizontal lines from left to right and from bottom to top
			Vertex {
				height : float
				temperature : float
				humidity : float
				(vegetation : float)
			}
		]
	}
	...
]
```

## Editor
### Brush
- Circle
	- Center Radius (center = full strength)
	- Edge Radius (between center and edge linear falloff)

### Terrain Sculpt
- Raise/Lower
- Smooth
- Level

### Heatmaps
- Heatmap selection
- Draw Add/Erase
- Visualise a single heatmap clearly (simple shader)

## Implementation
### Heatmaps
#### Humidity
Vertex Color Channel: ![#0000ff](https://placehold.it/15/0000ff/000000?text=+) B

#### Temperature
Vertex Color Channel: ![#ff0000](https://placehold.it/15/ff0000/000000?text=+) R