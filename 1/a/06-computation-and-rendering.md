# Computation, Rendering and Interaction

## Execution target

Initial target is a browser application with a WebGL2 baseline. GPU-first means designing data and workloads to permit acceleration, not assuming all simulation logic belongs on the GPU.

WebGL2 does not provide general-purpose compute shaders. Suitable GPU work can use framebuffer passes, ping-pong resources and supported texture storage. Validate formats, renderability, limits and performance on target devices before choosing a permanent storage layout.

## CPU/GPU responsibilities

Initial CPU responsibilities:
- World and subsystem orchestration.
- Entity registration and lifecycle.
- Genome mutation and inheritance.
- Complex development and event resolution.
- Experiment management and serialization.
- Adaptive field hierarchy/allocation management.

Initial GPU candidates:
- Field transport and diffusion where benchmarks justify it.
- Field visualization.
- Organism and environment rendering.
- Later, spatial or organism updates if profiling demonstrates a benefit.

Maintain a correct CPU reference for numerical rules. GPU results must be validated against it.

## Field representation

Potential storage options include 3D textures, texture atlases or compatible arrangements. Selection depends on device support, sampling requirements, sparse-brick mapping overhead and transfer costs. Adaptive resolution transitions require explicit state transfer/interpolation.

## Rendering model

The visual layer should provide:
- Immersive 3D world and camera.
- Organic/bioluminescent material language.
- Meaningful field visualization.
- Entity selection and inspection.
- Optional scientific overlays and measurement views.
- Timeline and event inspection.

Visual complexity must not determine simulation truth. Rendering geometry may be richer or simpler than collision and analytical geometry.

## Interaction

Mobile-first controls. No essential hover interactions. Camera navigation, selection, inspection, settings, scenario editing, timeline and snapshot controls should be reachable through touch-friendly UI.

## Profiling

Record CPU tick cost, GPU pass cost, memory use, field allocation overhead, entity throughput and frame time. Maintain a target-device profile for the user's Adreno 710 mobile GPU, but do not tune solely to one device at the expense of correctness or portability.

## Progressive GPU migration

1. Correct CPU reference and deterministic tests.
2. GPU rendering and field visualization.
3. Profile field solver and move suitable passes to GPU.
4. Profile spatial queries and entity updates.
5. Migrate only workloads where measured speedup exceeds transfer/synchronization costs.
