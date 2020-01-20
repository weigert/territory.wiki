# Features Master
## Reading
- Implemented Feature
- _Not Implemented Yet_

## Milestone List

In no particular order, here are the major aspects which I would like to have in this simulation.

- Inventory and Resource Hierarchy System
- Buildings and Individual Agent Progression
- Agent Groups and Social Interaction
- World Generation and Complex Systems

## Features
### Game Engine

#### Input Handling
- Movement Keys rotate according to camera rotation
-
- _Better Handling for Simultaneous / Multi-Tick Inputs_

#### Renderer 

##### Sprites
- Full Sprite Animation Pipeline
- 

##### Shaders
- Shadow Mapping
- Normal Mapping
- Day Night Cycle
- FBO rendering for fancy effects
  - Water Reflections
- _Arbitrary Water Reflections (might never do this - very expensive)_
- Sprite Texture Shadows
- Transparent Selection Volumes (i.e. look into buildings through walls)
- _Bloom Effect_
- _Particle Handling_
- _Sprite Texture Picking (i.e. outlining upon selection)_

##### Meshing
- Greedy Meshing for Voxel Data
- Support for differently shaped blocks WITH GREEDY MESHING
- Only remesh chunks which are freshly loaded
- Doing a world edit simply adds cube vertices to the chunk mesh for speed
- Choice of block color based on bezier curves, parameterized by hashed block position for simple variation
- _Support for textured surfaces (aesthetic choice, but also some distinct uses_
- _Implement more block shape prototypes_
  - Loading from a resource file would be best!
  - Grasses, plants, slopes, steps, slabs, pillars, beams, small objects
- _Reimplement LOD upon Zoom-Out_

#### World Saving / Loading
- Multiple possible save files, loading via commandline argument
- Convert flat array to octree and back for compact storage file sizes
- Chunks are loaded dynamically according to the camera position
- World sizes are theoretically arbitrary (limited by storage size and loading times due to single region file)
- World edits are stored in an editBuffer and written to memory on chunk deload
- _Split single world region file into multiple region files for faster access_
- _Multithread Chunk Saving and Loading_
- _Reduce flat array size by using bytes instead of ints_

#### 

### World Generation



To-Do Master

