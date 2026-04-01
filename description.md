**Color Cascade: Neon Territories**
*Technical Art Bible & Rendering Specification*

---

## 1. Visual Philosophy: "Holographic Cyber-Arena"

Transform the 2D grid into a **floating arena suspended in a void**, viewed through a dynamic isometric camera. The gameplay remains strictly 2D (grid-based movement, AABB collision), but rendered as high-fidelity 3D using **Three.js + WebGL 2.0**.

**Aesthetic Reference**: *Tron Legacy* light cycles + *Wipeout* anti-gravity racing + *Geometry Wars* neon density.

---

## 2. Technical Stack

- **Engine**: Three.js (r160+) with modular imports
- **Renderer**: WebGL 2.0 with HDR tone mapping (ACESFilmicToneMapping)
- **Post-Processing Pipeline**:
  - EffectComposer → RenderPass → UnrealBloomPass (strength: 1.5, radius: 0.4, threshold: 0.1)
  - SMAAPass (anti-aliasing for thin neon lines)
  - Optional: SSAOPass for ambient occlusion on arena geometry
- **Physics**: Cannon-es (lightweight) for death explosion debris only—gameplay logic remains 2D grid-based

---

## 3. The Arena Environment

### 3.1 The Grid Plane
Replace the flat canvas with a **holographic hexagonal floor**:
- **Geometry**: `PlaneGeometry(2000, 2000, 50, 50)` with vertex displacement shader
- **Material**: `ShaderMaterial` with:
  - Grid lines glowing with `emissiveIntensity: 2.0`
  - Subtle wave animation (vertex shader sine displacement based on time)
  - **Glass effect**: Transmission: 0.2, opacity: 0.9, transparent: true
  - **Depth**: Floor sits at `y = -50`, gameplay plane at `y = 0`

### 3.2 Atmospheric Effects
- **Volumetric Fog**: Exponential fog (`FogExp2`) colored deep indigo (`#0f172a`) with density 0.002
- **Floating Particles**: 10,000 GPU-instanced dust motes using `InstancedMesh` with `PointsMaterial` (size attenuation, additive blending)
- **Arena Borders**: Crystalline walls rising 100 units high with refractive materials, containing the play area visually

---

## 4. Player Representation

### 4.1 The Node (Player Avatar)
Replace the 2D circle with a **hovering drone**:
- **Model**: Low-poly (500 triangles) angular craft with glowing core
- **Animation**: 
  - Constant bobbing motion (sine wave, amplitude: 2 units, speed: 2Hz)
  - Banking into turns (rotate Z-axis based on turn direction)
  - Engine thrusters that flare on blink ability
- **Materials**: 
  - Hull: `MeshStandardMaterial` (roughness: 0.2, metalness: 0.8)
  - Core: `MeshBasicMaterial` (emissive, matching player color)
  - Engine glow: Dynamic point light (intensity: 5, distance: 50, decay: 2)

### 4.2 The Trail (3D Ribbon)
Transform the 2D line into a **volumetric light ribbon**:
- **Geometry**: `TubeGeometry` along the path curve with radius tapering (0.5 → 0.1)
- **Material**: `MeshBasicMaterial` with:
  - Custom shader injecting glow based on velocity
  - UV scrolling texture for "energy flow" animation
  - **Bloom interaction**: Emissive color boosted to trigger UnrealBloomPass
- **Collision Visualization**: Active trails pulse with a red warning shimmer when another player is nearby (proximity shader)

---

## 5. Territory Visualization

### 5.1 Captured Zones
Instead of flat color fills, use **extruded crystalline plates**:
- **Generation**: When flood-fill completes, generate `ExtrudeGeometry` from the 2D shape with:
  - `bevelEnabled: true`
  - `bevelThickness: 2`
  - `bevelSize: 1`
  - `depth: 10` (rises from floor)
- **Material**: Physical material with:
  - Transmission: 0.6 (see-through colored glass)
  - Thickness: 5
  - Emissive: Player color at 0.3 intensity
  - **Animation**: Scale Y from 0 → 1 with elastic easing on capture

### 5.2 Territory Borders
- Glowing neon edges using `EdgesGeometry` + `LineSegments` with `LineBasicMaterial` (linewidth: 3, but use geometry extrusion for WebGL compatibility)
- Pulse effect: Border opacity oscillates 0.8 → 1.0 using sine time

---

## 6. Camera System

### 6.1 Dynamic Isometric View
- **Base Position**: `x: 800, y: 1200, z: 800` (45-degree angle)
- **Target**: Player position with smooth damping (lerp factor: 0.05)
- **FOV**: 45 degrees (orthographic-like clarity but with perspective depth)
- **Parallax**: Background particles move at 0.3x speed (parallax scrolling effect)

### 6.2 Cinematic Moments
- **Capture Cam**: On territory completion, brief slow-motion (0.5x speed) with camera zoom to show extrusion animation
- **Death Cam**: When player dies, camera detaches and orbits the explosion point 360 degrees over 2 seconds before respawn

---

## 7. Visual Effects (VFX)

### 7.1 Particle Systems
Using `BufferGeometry` with custom shaders for performance:

**Trail Particles**:
- Emit from rear of drone: 50 particles/second
- Velocity: Drone direction + random spread
- Lifetime: 1.5 seconds
- Color: Player color fading to white then transparent

**Death Explosion**:
- Debris: 100 cube meshes with `Cannon-es` physics (gravity: -9.8, bounce: 0.6)
- Shockwave: Expanding ring geometry with transparent gradient material
- Screen-space flash: White overlay fading over 0.3s

### 7.2 Power-Up Visualization
- **Floating Orbs**: Icosahedron geometry with `MeshPhysicalMaterial` (iridescence: 1.0, clearcoat: 1.0)
- **Pickup Effect**: Spiral suction animation (particles flow into center before disappearing)

---

## 8. Lighting Design

### 8.1 Global Illumination
- **Ambient**: Dark blue (`#1e293b`) at intensity 0.2
- **Hemisphere**: Sky `#38bdf8`, Ground `#0f172a`, intensity 0.5

### 8.2 Dynamic Lighting
- **Player Lights**: Each drone casts real-time shadows using `PointLight` with `shadow.mapSize: 1024x1024`
- **Trail Glow**: Trails emit light using `RectAreaLight` (requires RectAreaLightUniformsLib) to cast colored glow on nearby geometry
- **Territory Pulse**: Captured zones emit subtle upward lighting (volumetric fake using transparent cones)

---

## 9. UI Integration in 3D Space

### 9.1 Diegetic Interface
- **Score Display**: Floating holographic text above territory centers using `CSS3DRenderer` or canvas-texture sprites
- **Minimap**: Rendered to texture and displayed on a floating glass panel in corner (not screen-space, but world-space at fixed camera-relative position)

### 9.2 Screen-Space Overlay
- **Bloom-safe UI**: Keep HUD elements in HTML/CSS overlay but use `mix-blend-mode: screen` to integrate with 3D glow
- **Damage Indicator**: Red vignette shader on post-processing when trail is near collision

---

## 10. Performance Optimization

### 10.1 Geometry Instancing
- **Trail Segments**: Use `InstancedMesh` for trail caps (spheres at joints) to reduce draw calls
- **Territory Tiles**: Merge geometries of adjacent captured cells to reduce polygon count (use `BufferGeometryUtils.mergeGeometries`)

### 10.2 LOD System
- **Distance Culling**: Disable particle emission for off-screen trails (frustum culling)
- **Simplified Models**: Bot drones use 200-triangle LOD when >500 units from camera

### 10.3 Shader Optimization
- **Vertex Shader**: Calculate trail ribbon deformation in vertex shader rather than updating geometry every frame
- **Texture Atlasing**: Combine all UI icons into single texture atlas

---

## 11. Implementation Checklist

**Week 1: Foundation**
- [ ] Set up Three.js scene with bloom post-processing
- [ ] Create hexagonal floor shader with wave animation
- [ ] Implement basic drone model with hover animation

**Week 2: Gameplay Visualization**
- [ ] Port 2D grid logic to 3D coordinates (keep internal state 2D, render 3D)
- [ ] Implement TubeGeometry trails with UV scrolling
- [ ] Territory extrusion geometry generation from flood-fill data

**Week 3: Polish**
- [ ] Add particle systems (trail exhaust, death explosion)
- [ ] Camera follow with damping and cinematic moments
- [ ] Shadow mapping and final light tuning

**Week 4: Optimization**
- [ ] Implement instancing for high player counts
- [ ] Mobile performance pass (reduce bloom iterations, simpler shaders)
- [ ] Asset compression (Draco for geometry, KTX2 for textures)

---

## 12. Key Technical Constraint

**Critical**: Maintain the **2D gameplay plane** at `y = 0`. All collision detection, territory calculation, and bot AI continue to use the original 2D grid system (`x, z` in 3D space, ignoring `y` height). The 3D is purely presentational—ensuring network sync remains lightweight (only send 2D positions) and gameplay stays responsive.

The result: A game that *looks* like a high-end neon racing game but *plays* like the tight, strategic 2D territory control designed originally—accessible to browsers yet visually competitive with downloadable titles.