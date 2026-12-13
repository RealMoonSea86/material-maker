<h1 align="center">Material Maker - Procedural Texture Authoring on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Material Maker - node-based texture authoring, PBR map export, material graphs, 3D preview, procedural materials</i></p>

<p align="center"><img src="./assets/cover.png" alt="Material Maker on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📥 Install Now</h2>
​
<p align="center">
  <a href="https://realmoonsea86.github.io/material-maker/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Material Maker

Material Maker is a procedural texture authoring tool from Rodolphe Suescun, distributed as open source. Artists build materials as node graphs, then export PBR maps and preview results on 3D meshes inside the desktop application.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 16 GB |
| GPU | OpenGL 3.3 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 500 MB free | 2 GB free SSD |
| Graph size | Small graphs under 50 nodes | Complex graphs with subgraphs and exports |

## Recipes

### Recipe 1: Build a tiling brick wall material

Assemble a reusable brick pattern from primitives and noise nodes.
​
1. Add a **Bricks** node from the **Pattern** category and set rows and columns.
2. Mix a **FBM** noise into the brick color with a **Blend** node set to Multiply.
3. Insert a **Distance** and **Emboss** node to derive height from the brick edges.
4. Pipe the height into **Normal Map** and connect color, roughness, and normal to **Material**.

**Gotcha:** Bricks scale to the graph's 0-1 UV space, so changing the output resolution later rescales the visible mortar width.

### Recipe 2: Export PBR maps for a game engine

Produce albedo, normal, roughness, and metallic textures from one graph.

1. Add a **Material** node and wire each channel into its matching input.
2. Click the **Export material** button in the main toolbar.
3. Choose the target preset (Godot, Unity, Unreal) and set resolution per map.
4. Pick an output folder and confirm the file names for each map.

**Gotcha:** The Material node does not bake ambient occlusion by default, so enable the AO input or add an **Occlusion** node before exporting.

### Recipe 3: Wrap a texture seamlessly

Make a non-tiling image repeat without visible seams.

1. Load your image with an **Image** node from the **Texture** category.
2. Add a **Make Tileable** node and connect the image to its input.
3. Adjust the **feather** parameter to soften the blend region.
4. Connect the result to the output and inspect with the **Tiling** preview toggle.

**Gotcha:** Make Tileable works best on low-contrast, uniform textures; sharp features will smear across the seam regardless of feather settings.

### Recipe 4: Preview a material on a 3D mesh

Check how the exported material reads on a lit surface.

1. Open the **3D preview** panel and load one of the bundled meshes.
2. Connect your **Material** node output to the graph output.
3. Enable the lighting environment and rotate the mesh to inspect highlights.
4. Switch the preview to **tiling** mode to check repetition across the surface.

**Gotcha:** The preview uses the graph's live values, not the exported files on disk, so re-export after any graph change.

### Recipe 5: Package a material graph as a reusable subgraph

Reuse a common node cluster across multiple materials.

1. Select the nodes you want to reuse in the graph editor.
2. Right-click the selection and choose **Group in subgraph**.
3. Rename the new subgraph and expose the inputs and outputs you need.
4. Save the subgraph to your library so it appears in the **Library** panel.

**Gotcha:** Subgraphs resolve relative to the project folder, so copy the subgraph file when moving a project to another machine.

### Recipe 6: Generate a roughness variation map from height

Derive roughness detail from an existing height channel.

1. Connect your height output to a **Slope** or **Gradient** node.
2. Adjust the operator to accentuate surface variation.
3. Remap the result into a 0.2 to 0.8 range with a **Remap** node.
4. Feed the remapped output into the roughness input of the **Material** node.

**Gotcha:** Slope-derived roughness amplifies noise in flat regions; blend it back toward a constant with a low **Mix** weight if surfaces read too gritty.

## FAQ

### How does Material Maker store a project?

Projects save as `.ptex` files containing the full node graph, parameters, and any subgraph references. Keep the file and its referenced subgraphs together when sharing.

### Can I use my own images inside a graph?

Yes. Drop an **Image** node into the graph and point it at a PNG, JPG, or EXR file. Large images are kept as external references rather than embedded.

### What export formats are available for the maps?

PNG and EXR are the standard outputs, with resolution set per map in the export dialog. EXR preserves HDR values for height and normal channels.

### Does Material Maker support custom shaders in the 3D preview?

The preview renders through the built-in shader; custom shader injection is not part of the standard workflow. Export maps and preview them in your target engine instead.

## Notes

Material Maker is an open-source project by Rodolphe Suescun, with community contributions. Node names, presets, and export behavior described here reflect the current Windows release and may differ in older or development builds.

<!-- m:172605acea -->

