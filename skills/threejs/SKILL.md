---
name: threejs
description: "three.js API reference (r188, WebGL + WebGPU/TSL) consolidated from CloudAI-X/threejs-skills: fundamentals, geometry, materials, lighting, textures, animation, loaders, shaders, postprocessing, interaction, performance, labels, physics, audio, exporters, asset pipeline, React Three Fiber, WebXR. Use when writing or debugging three.js scene code — renderer setup, PBR materials, shadow acne, instancing, label overlays, post effects, or when an API name from training data may be outdated (HDRLoader, Timer, RenderPipeline). This is the API reference layer; workflow skills stay separate: code-3d-explainer (explainer video pipeline), threejs-animatic (previz/blocking), isometric-style (Blender diorama art direction)."
license: MIT
metadata:
  author: CloudAI-X (upstream), consolidated locally
  source: https://github.com/CloudAI-X/threejs-skills
  upstream-commit: 9dd1234 (2026-12-23)
  installed: 2027-01-01
---

# three.js reference (CloudAI-X, consolidated)

Upstream ships 18 separate skills; merged here into one skill with the full text of
each topic in `references/threejs-<topic>.md` to avoid redundancy, following the
local merge rule. Read only the topic file(s) the task needs.

## Why this exists

Training data mixes three.js releases. Between r160 and r188 a lot changed:
`RGBELoader` → `HDRLoader`, `Clock` → `Timer`, `PostProcessing` →
`RenderPipeline`, `SSAOPass`/`GTAOPass`/`SSRPass` removed, `LightProbe` no longer
lights, WebGL 1 gone, docs now push `WebGPURenderer` + TSL for custom shaders.
Each reference file has a Common Mistakes list of outdated patterns. Check it
before writing scene code from memory.

Targets: three.js r188 (`three@0.188`), React Three Fiber 9.8 / drei 10.7,
gltf-transform 4.5. Examples use `WebGLRenderer`; every file also has a
WebGPU/TSL section.

## Topic index (references/)

| File | Covers |
| --- | --- |
| threejs-fundamentals | Version/imports, renderer, loop, color, cleanup — start here for a new scene |
| threejs-geometry | Merging, instancing, BatchedMesh, 3D text, pivots, points/lines |
| threejs-materials | PBR/physical materials, map color spaces, blending, stencil, node materials |
| threejs-lighting | Light types, physical units, shadows, HDR environments, probe grids |
| threejs-textures | Color spaces, UV channels, KTX2, HDR, render targets, memory |
| threejs-animation | Mixer, track names, Bezier tracks, clip tools, TSL motion |
| threejs-loaders | glTF + Draco/meshopt/KTX2, HDR, PLY, USD, disposal |
| threejs-shaders | ShaderMaterial, chunks, TSL node materials |
| threejs-postprocessing | EffectComposer, built-in effects, WebGPU RenderPipeline (bloom, DOF, AO) |
| threejs-interaction | Raycasting, controls, gizmos, drag, box selection |
| threejs-performance | CPU/GPU timing, draw calls, memory, fill rate, compile stalls |
| threejs-labels | HTML labels, sprites, occlusion hiding, hotspots |
| threejs-physics | Rapier rigid bodies, colliders, fixed step, character controller |
| threejs-audio | Music, positional audio, autoplay rule, audio-reactive |
| threejs-exporters | glTF, STL, USDZ, OBJ, PLY, EXR, screenshots |
| threejs-asset-pipeline | gltf-transform compression + matching loader setup |
| threejs-react-three-fiber | R3F 9 + drei helpers |
| threejs-webxr | VR/AR sessions, controllers, hands, hit testing |

## Local adaptation — Tsuki Studio diorama pipeline

- Our scenes render deterministically frame-by-frame (seek per frame, headless
  Chrome) at native 1080×1920; no realtime loop assumptions. `Timer`/clock
  patterns from fundamentals do not apply to the render path — time is a pure
  function of frame index.
- Current scenes pin three.js r185 (code-3d-explainer). Before using an r188-only
  API from these references, either verify it exists in r185 or bump the pin and
  re-run the QA contact sheet. Do not silently mix versions.
- Most relevant topics for diorama work: materials + textures (light procedural
  texture, per-material roughness, keep the clean voxel look — not realistic),
  lighting (soft contact shadows so elements sit on the ground), labels (recap
  tag names), geometry (instancing for repeated voxel elements), performance
  (draw calls = render minutes locally), postprocessing (subtle bloom/grading
  only if it survives the anti-slop gate).
- Camera standard (user, 2027-01-01): per step wide → smooth zoom in → hold →
  smooth zoom out → zoom in to next step; recap tag names stay wide, no zoom.
- Sound effects are procedural and mixed in audio post, not three.js audio;
  threejs-audio applies only to interactive/browser scenes.

## Install notes

Installed 2027-01-01 at user request (`npx skills add CloudAI-X/threejs-skills`).
No install script was run: repo is pure markdown (18 SKILL.md + README + MIT
LICENSE, no package.json, no scripts). Consolidated into this single skill
instead of 18 folders. Nothing was skipped for duplication — no existing skill
covers the general three.js API; code-3d-explainer, threejs-animatic, and
isometric-style are workflow/art-direction skills and remain separate.
