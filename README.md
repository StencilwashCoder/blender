# Medieval Fantasy Village

A walkable first-person medieval fantasy village built in Blender and exported to Godot.

[![Blender](https://img.shields.io/badge/Blender-3.0+-orange.svg)](https://www.blender.org/)
[![Godot](https://img.shields.io/badge/Godot-4.0-blue.svg)](https://godotengine.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This project creates a medieval fantasy village with 10+ buildings that can be explored in first-person in Godot. The pipeline uses Blender (with blender-mcp) for 3D modeling and Godot 4 for the game engine.

**Pipeline:** Blender → GLTF Export → Godot 4 → First-Person Game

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

## Features

### Buildings (10 Total)

| Building | Description | Size |
|----------|-------------|------|
| Cottages (6) | Timber-frame with plaster walls, thatched roofs | ~6m x 8m |
| Tavern/Inn | 2 stories, largest building with bar and bedrooms | ~12m x 10m |
| Blacksmith | Open-front workshop with forge and anvil | ~8m x 6m |
| Chapel | Stone construction with pews and altar | ~8m x 12m |
| Market Area | 3-4 open wooden stalls with awnings | Variable |
| Well/Plaza | Stone well with wooden roof, cobblestone ground | ~20m diameter |

### Materials Palette

- **Wood:** Dark brown timber beams
- **Plaster:** Off-white/cream walls
- **Stone:** Gray cobblestone and chapel walls
- **Thatch:** Golden-brown roofs
- **Shingles:** Dark wooden roof tiles

## Getting Started

### Prerequisites

- [Blender 3.0+](https://www.blender.org/download/)
- [Godot 4](https://godotengine.org/download)
- [blender-mcp addon](https://github.com/ahujasid/blender-mcp)

### Installation

1. **Install Blender and Godot**
   ```bash
   # Download from official websites
   ```

2. **Install blender-mcp addon**
   ```bash
   # Download the addon from https://github.com/ahujasid/blender-mcp
   # Install via Blender → Edit → Preferences → Add-ons → Install
   ```

3. **Clone this repository**
   ```bash
   git clone https://github.com/EricGrill/blender.git
   cd blender
   ```

## Project Structure

```
blender/
├── blender/
│   └── village.blend       # Main Blender file
├── exports/
│   └── village.glb         # Exported GLTF model
├── docs/
│   └── plans/              # Design documents
└── godot/                  # Godot project files
    ├── project.godot
    ├── scenes/
    │   ├── village.tscn
    │   └── player.tscn
    └── scripts/
        └── player.gd
```

## Development Workflow

### Phase 1: Build in Blender

1. Create flat terrain with grass material
2. Lay out plaza with cobblestone ground and well
3. Create dirt road paths
4. Build cottage template, duplicate and vary
5. Build tavern, blacksmith, chapel
6. Add market stalls and props

### Phase 2: Export

1. Organize objects into collections per building
2. Apply all modifiers
3. Export as glTF 2.0 (.glb)
4. Settings: +Y up, include materials

### Phase 3: Godot Integration

1. Create new Godot 4 project
2. Import .glb file
3. Add collision shapes to buildings
4. Create first-person player controller
5. Add lighting and environment

## Technical Specifications

### Scale
- Plaza: ~20m diameter
- Roads: 4-5m wide
- Total village: ~100m x 100m
- Player height: 1.8m

### Game-Ready Constraints
- Door openings: 2m tall, 1m wide minimum
- Interiors spacious enough to navigate
- Separate mesh per building
- Simple materials (GLTF-compatible)

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Built with [blender-mcp](https://github.com/ahujasid/blender-mcp) for AI-assisted modeling
- Powered by [Blender](https://www.blender.org/) and [Godot](https://godotengine.org/)
