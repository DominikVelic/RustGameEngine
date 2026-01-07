# TSGameEngine (TypeScript + WebGPU)

A lightweight, experimental game engine written in **TypeScript**, using **WebGPU** for high-performance rendering.  
This engine is designed to explore modern graphics programming and build a modular, extensible architecture for 2D/3D games.

---

## 🚀 Features (Current)
- Custom game loop written in TypeScript  
- WebGPU initialization layer (adapter → device → canvas context)  
- Basic rendering pass (clear color)  
- Modular engine folder structure  
- Hot-reload development environment (Vite)
- Render pipeline + shader system  
- Draw a triangle (first GPU geometry)  

---

## 🛠 Planned Features (Roadmap)
- Mesh + vertex buffer system  
- Sprite rendering  
- Scene management
- Drawing sprites
- Camera system
- Scene management
- Shadow maps
- Input system (keyboard, mouse)  
- Asset loader/importer (textures, JSON, shaders)
- Model loading (FBX/GLTF)
- Build systems
- Optional ECS architecture  
- 2D renderer and/or 3D renderer  
- Physics
- Collisions
- Lighting/shading
- Materials
- Tools (debug overlay, profiler)
- Editor
- Tilemap tools
- Animation tools and system
- Custom scripting system or Lua
- Audio system
- Packaging/build pipeline
- Level editor
- Navmesh
- Physics solver
- Particle system
- Networking
- Optimization tools
- BVH (Bounding Volume Hierarchy)
- Light maps


---

## TODO for our first strategy game
- create isomorphic view ()


### Requirements and dependencies:
- node v24.9.0
- npm 11.6.0

### Setup: 
in base folder
```bash npm install ```
in ./TSBasedGame/
``` bash npm install ```

To run the project use:
```bash npm run dev ``` in ./TSBasedGame
