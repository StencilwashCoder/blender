# Medieval Fantasy Village - Design Document

A walkable first-person village built in Blender (via blender-mcp) and exported to Godot.

## Overview

**Goal:** Create a medieval fantasy village with 10 buildings that can be explored in first-person in Godot.

**Pipeline:** Blender (blender-mcp) → GLTF Export → Godot 4 → First-Person Game

## Village Layout

```
                    [Future expansion]
                           |
    [Cottage 1]----[Cottage 2]----[Chapel]
         |              |              |
    [Blacksmith]====[PLAZA/WELL]====[Tavern/Inn]
         |              |              |
    [Cottage 3]----[Market Area]----[Cottage 4]
                        |
                   [Cottage 5]----[Cottage 6]
                        |
                   [Village Entry]
```

**Scale:**
- Plaza: ~20m diameter
- Roads: 4-5m wide
- Total village: ~100m x 100m
- Player height: 1.8m

## Buildings

### Cottages (6 variations)
- Timber-frame with plaster walls
- Thatched or wooden shingle roofs
- Interior: main room with fireplace, optional bedroom
- Furniture: table, chairs, bed, chest, fireplace
- Size: ~6m x 8m

### Tavern/Inn
- 2 stories, largest building
- Ground floor: main hall, bar, tables, fireplace
- Upper floor: 2-3 bedrooms via interior stairs
- Hanging sign outside
- Size: ~12m x 10m

### Blacksmith
- Open-front workshop
- Forge, anvil, workbench, wall tools
- Attached living quarters
- Size: ~8m x 6m

### Chapel
- Stone construction
- Wooden pews, altar
- Bell tower or steeple
- Size: ~8m x 12m

### Market Area
- 3-4 open wooden stalls with awnings
- Crates and barrels as props
- Walkable between stalls

### Well/Plaza
- Stone well with wooden roof
- Cobblestone ground

## Technical Requirements

### Game-Ready Constraints
- Door openings: 2m tall, 1m wide minimum
- Interiors spacious enough to navigate
- Separate mesh per building
- Simple materials (GLTF-compatible)

### Materials Palette
- **Wood:** Dark brown timber beams
- **Plaster:** Off-white/cream walls
- **Stone:** Gray cobblestone and chapel walls
- **Thatch:** Golden-brown roofs
- **Shingles:** Dark wooden roof tiles

## Implementation Steps

### Phase 1: Setup
1. Install Blender 3.0+
2. Install blender-mcp addon from https://github.com/ahujasid/blender-mcp
3. Connect Blender to Claude via sidebar panel
4. Install Godot 4

### Phase 2: Build in Blender
1. Create flat terrain with grass material
2. Lay out plaza with cobblestone ground and well
3. Create dirt road paths
4. Build cottage template, duplicate and vary for 6 cottages
5. Build tavern with 2-floor interior
6. Build blacksmith with open workshop
7. Build chapel
8. Add market stalls
9. Add props: trees, bushes, barrels, crates

### Phase 3: Export
1. Organize objects into collections per building
2. Apply all modifiers
3. Export as glTF 2.0 (.glb)
4. Settings: +Y up, include materials

### Phase 4: Godot Integration
1. Create new Godot 4 project
2. Import .glb file
3. Add StaticBody3D + collision shapes to buildings
4. Create CharacterBody3D player with Camera3D
5. Add first-person movement script
6. Add DirectionalLight3D (sun) and WorldEnvironment

## File Structure

```
project/
├── blender/
│   └── village.blend
├── exports/
│   └── village.glb
└── godot/
    ├── project.godot
    ├── scenes/
    │   ├── village.tscn
    │   └── player.tscn
    └── scripts/
        └── player.gd
```
