# Architecture Decision Record

This file records decisions already made for the initial project direction. Revisit them only with evidence and an explicit decision update.

## ADR-001: Hybrid ecology

**Decision:** Use discrete organisms interacting with continuous environmental fields.

**Reason:** Organism identity, lifecycle and reproduction benefit from discrete entities; resource gradients, signals and environmental conditions require spatially continuous behaviour.

## ADR-002: Multi-level living organization

**Decision:** Model individuals, colonies, persistent self-organizing structures and ecological networks.

**Constraint:** A collective is not automatically an evolutionary unit. Persistence, propagation/reproduction, variation and selection criteria must be defined.

## ADR-003: Hybrid energy economy

**Decision:** Include environmental harvesting, resource consumption, predation, symbiosis, decomposition and recycling.

**Constraint:** Energy and matter use separate ledgers and explicit transfers.

## ADR-004: Fully 3D configurable world

**Decision:** Use a fully three-dimensional world with configurable boundary conditions.

**Boundary modes:** Periodic, reflective, absorbing, open; custom modes may be added through explicit contracts.

## ADR-005: Adaptive sparse 3D fields

**Decision:** Use a hierarchical spatial index with sparse fixed-size field bricks and adaptive refinement/coarsening.

**Initial candidate:** 8×8×8 cells per brick. This is a starting point for profiling, not a permanent guarantee.

## ADR-006: Hybrid morphology

**Decision:** Combine modular structural morphology with implicit geometry and continuous development.

**Constraint:** Biological, collision, rendering and analytical representations remain separable.

## ADR-007: Individual and collective inheritance

**Decision:** Support individual inheritance and explicitly mechanized collective inheritance.

**Constraint:** Collective inheritance must have a concrete transmission mechanism.

## ADR-008: Progressive physical fidelity

**Decision:** Increase physical fidelity per subsystem as needed and justified.

**Reason:** Avoid forcing expensive high-fidelity models across every organism and subsystem from the start.

## ADR-009: Abstract generative presentation

**Decision:** Present an abstract generative environment with optional scientific inspection.

**Constraint:** Visual encoding should remain conceptually grouped and meaningful, not decorative HUD clutter.

## ADR-010: GPU-first hybrid execution

**Decision:** Design for GPU acceleration but retain CPU orchestration and reference implementations.

**Constraint:** WebGL2 has no general-purpose compute shader stage. Choose GPU storage and passes only after capability checks and profiling.

## ADR-011: Deterministic staged simulation

**Decision:** Use a fixed logical timestep, staged subsystem updates, explicit commit barriers and seeded subsystem random streams.

**Constraint:** Cross-device bit-identical results are not assumed; comparison tolerances must be declared.
