# Color Cascade Vertical Slice Plan

## Goal

Build a playable single-page vertical slice of **Color Cascade: Neon Territories** in this Next.js repo, with a strict **2D-authoritative gameplay simulation** and a **3D Three.js neon presentation**.

## Confirmed Scope

- Target: **Vertical slice** (not full spec-complete production roadmap).
- Must include:
  - 2D grid movement, trails, loop closure, flood-fill capture, collision/death/respawn
  - one AI bot using same simulation rules as player
  - isometric camera follow, holographic floor feel, glowing trails + bloom, fog + ambient particles
- Must preserve core constraint:
  - Gameplay/state uses 2D grid plane only (`x,z` mapped from grid)
  - `y` is visual-only and excluded from gameplay/collision/capture logic

## Implementation Plan

### Phase 1 - Project and Runtime Setup

1. Update dependencies for rendering pipeline:
   - Add `three` and `postprocessing` stack support needed for bloom pipeline (`EffectComposer`, `RenderPass`, `UnrealBloomPass` via Three examples).
2. Replace starter landing page with game shell and HUD mount point.
3. Set page metadata/title to game branding.

### Phase 2 - 2D Simulation Core (Authoritative Game Logic)

1. Create shared game config/types for deterministic simulation:
   - Grid dimensions, tick rate, movement cadence, respawn delay, colors, capture thresholds.
2. Implement fixed-step simulation loop:
   - Tick-based updates independent from render frame rate.
3. Implement movement system:
   - Cardinal turns (`WASD`/arrows), no diagonal movement, bounds checks.
4. Implement trail model:
   - Outside owned territory => active trail accumulation.
   - Re-enter own territory => close trail event trigger.
5. Implement territory capture:
   - Use loop closure blockers + boundary-seeded flood-fill.
   - Non-reachable interior region becomes captured by closing player.
6. Implement collision/death/respawn:
   - Border/trail collisions (including active opponent trails) kill actor.
   - Dead actor clears active trail, respawns at safe cell after delay.

### Phase 3 - Bot AI

1. Add one bot controller using same actor model and rules.
2. Bot policy:
   - Exit territory to draw loop opportunistically.
   - Bias return-to-home when trail grows risky.
   - Simple short-horizon danger checks to reduce immediate suicides.

### Phase 4 - Three.js Rendering Layer (Presentation Only)

1. Create scene bootstrap and lifecycle:
   - Renderer, scene, camera, lights, fog, composer, resize handling.
2. Implement isometric-follow camera:
   - Base offset around player with damped target lerp.
3. Build environment:
   - Holographic floor mesh below gameplay plane (`y < 0`) with subtle animated wave effect.
   - Atmospheric particles (`Points`) and deep indigo fog.
4. Render entities:
   - Player/bot drones as lightweight procedural meshes with emissive cores.
   - Trails as glowing line/ribbon geometry derived from 2D trail points.
   - Territory as raised plate tiles/merged surfaces with brief capture-rise animation.
5. Post-processing:
   - Bloom pipeline tuned to make trails and cores read as neon.

### Phase 5 - Input, UI, and Game Loop Integration

1. Add keyboard input adapter feeding intent into simulation (not direct transform mutation).
2. Build HTML HUD overlay:
   - Owned percentage, alive/dead state, bot stats, restart hint.
3. Hook simulation snapshots to render sync each frame:
   - Simulation remains source-of-truth.
   - Renderer consumes interpolated/extracted state only.

### Phase 6 - Stability and Performance Pass (Vertical Slice Level)

1. Clamp device pixel ratio and particle counts for browser stability.
2. Ensure strict disposal on unmount/HMR:
   - Geometries/materials/textures/passes/renderer/event listeners.
3. Add lightweight quality constants for bloom strength/particle density.

## Planned File Changes

### Modify

- `package.json`
- `src/app/page.tsx`
- `src/app/layout.tsx`
- `src/styles/globals.css`

### Add

- `src/components/game/GameCanvas.tsx`
- `src/components/game/GameHUD.tsx`
- `src/game/config.ts`
- `src/game/types.ts`
- `src/game/core/state.ts`
- `src/game/core/simulation.ts`
- `src/game/core/movement.ts`
- `src/game/core/trail.ts`
- `src/game/core/capture.ts`
- `src/game/core/collision.ts`
- `src/game/core/spawn.ts`
- `src/game/ai/botPolicy.ts`
- `src/game/input/keyboard.ts`
- `src/game/render/scene.ts`
- `src/game/render/postprocess.ts`
- `src/game/render/entities.ts`
- `src/game/render/particles.ts`
- `src/game/render/sync.ts`
- `src/game/utils/grid.ts`
- `src/game/utils/dispose.ts`

## Technical Decisions

- Use raw Three.js (not R3F) for tighter control of fixed-step simulation + rendering synchronization.
- Keep simulation pure TypeScript and framework-agnostic; React layer only mounts canvas and HUD.
- Perform capture flood-fill only on loop-closure events, not every frame, to keep CPU usage predictable.
- Start with practical visuals (neon readability + bloom + atmosphere) and defer heavy extras (Cannon debris, SSAO, complex cinematic cameras, LOD system).

## Verification Plan

### Commands

1. `npm install`
2. `npm run lint`
3. `npm run typecheck`
4. `npm run build`
5. `npm run dev`

### Functional Acceptance Checks (In Browser)

1. Player moves on strict grid with cardinal directions only.
2. Leaving owned area starts a visible trail; re-entry closes loop and captures enclosed area.
3. Colliding with wall/trail causes death and delayed respawn.
4. Bot moves autonomously, creates loops, captures territory, and can die/respawn.
5. Camera follows with isometric feel; neon bloom/fog/particles are clearly visible.
6. Route reload/unmount does not leave duplicate canvases, leaking listeners, or runaway RAF loops.

## Risks and Mitigations

- Flood-fill spikes on large maps -> keep moderate grid size and event-driven fill only.
- Trail collision edge cases -> centralize collision ordering and actor resolution rules.
- GPU cost from bloom/particles -> quality knobs + DPR cap.
- Three.js memory leaks in hot reload -> explicit disposal utility used by all render modules.
