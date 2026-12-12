# World and Field Systems

## World

The world is fully three-dimensional, procedurally generated and configurable. Each axis supports configurable boundary conditions:
- Periodic.
- Reflective.
- Absorbing.
- Open.
- Custom (future extension with an explicit contract).

Procedural environments should be heterogeneous rather than uniform noise. Terrain/medium structure, gradients, resource pockets and environmental constraints should create spatially meaningful niches.

## Volumetric fields

Initial field candidates:
- Energy availability.
- Nutrient concentration.
- Chemical signals.
- Temperature.
- Biological activity.
- Moisture.

Future fields may represent toxicity, oxygen/oxidants, pH-like conditions, pressure, light, waste products and other domain-specific quantities.

Every field descriptor should define:
- Stable field ID and semantic name.
- Units and numeric/storage type.
- Update frequency.
- Spatial resolution policy.
- Diffusion/advection behaviour.
- Boundary behaviour.
- Conservation or boundedness rules.
- Sampling/interpolation policy.

## Sparse adaptive storage

Use a hierarchical spatial index with fixed-size bricks. Candidate initial brick size: 8×8×8 cells. Allocate bricks only where required. Refine where gradients, activity or numerical error justify it. Coarsen quiet regions with hysteresis.

Different fields may use different resolutions and update rates. A field's resolution policy must not silently change its semantics.

## Field operations

Initial solver scope:
- Sampling and interpolation.
- Diffusion.
- Transport/advection where appropriate.
- Source and sink application.
- Boundary handling.
- Refinement/coarsening transfer.

CPU reference implementations define expected numerical behaviour. GPU implementations must be compared against those references with explicit tolerances.

## Organism coupling

Organisms may:
- Sense local and neighbourhood field values.
- Consume or transform field quantities.
- Emit chemical or biological signals.
- Modify local environmental conditions.
- Transport materials or field effects.
- Create persistent environmental structures.

Field-to-organism and organism-to-field coupling occurs through explicit staged exchanges, not hidden mutation.

## Numerical requirements

- Define units and ranges for every field.
- Avoid unbounded numerical growth unless explicitly intended.
- Test stability under selected timestep and spatial resolution.
- Track mass/quantity transfer for conserved fields.
- Make interpolation and resolution transitions conservation-aware or appropriately bounded.
- Prevent adaptive allocation from thrashing under rapidly changing activity.
