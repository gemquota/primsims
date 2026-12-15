# C / 4 / A — Reaction-Diffusion Atlas

**Ethos:** continuous nonlinear field dynamics, independent of the molecular-sequence chemistry in C3A.

## Round 1 upgrade
- Three coupled scalar fields: substrate, activator and inhibitor/memory.
- Local nonlinear reaction terms and diffusion.
- Selectable periodic, reflective and fixed-value boundary handling.
- Spots, stripes, wavefront and noise initial conditions.
- Local perturbation pulses and export of complete scalar fields.
- Live heuristic pattern classification and field statistics.

## Interpretation
Pattern labels are descriptive heuristics, not formal bifurcation analysis. The fields are dimensionless and the reaction terms are phenomenological. This is not a calibrated chemical or biological model.

## Next research direction
Parameter sweeps, transition detection, spatial statistics and multi-resolution rendering.

## Round 2 · coupled field laboratory
- Selectable scalar, vector-labelled and hybrid field modes.
- Configurable Gray-Scott-like, Brusselator-like and excitable reaction families.
- Periodic, reflective, fixed and dynamic-interface boundary modes.
- Coupling, diffusion and interface mobility controls.
- Perturbation replay, field-state export and independent gradient, variance and entropy descriptors.
- Detector agreement is displayed as a heuristic confidence indicator.

**Limits:** the vector mode currently uses gradient-derived directional cues rather than a fully independent vector PDE solver. Dynamic interfaces are stochastic boundary perturbations, not a moving-boundary numerical method. Detector agreement is not calibrated uncertainty; parameter sweeps and formal bifurcation analysis remain future work. CPU lattice execution only; GPU acceleration was not justified or implemented in this pass.
