# Project 02 · Pixel Physics

**Status:** First runnable prototype  
**Model:** 2D discrete material lattice  
**Principle:** Every logical pixel is a physical cell. Its colour visualizes its material, temperature and motion.

[**Launch Pixel Physics →**](sim/)

## What it does

- Sand falls, piles and settles.
- Water flows and spreads through open spaces.
- Steam rises and can escape at the top.
- Temperature diffuses through neighbouring cells.
- Water evaporates, steam condenses, and ice melts/freezes.
- Fire acts as a temporary heat source.
- Paint materials and heat directly with touch or mouse.
- Pause, single-step, reset and load deterministic presets.

This is a cellular physical approximation, not a full fluid-dynamics or molecular simulation. The CPU typed-array implementation is the reference model; GPU acceleration is a later, measured optimization.

## Workbench

[Simulation Workbench v0.1](10-workbench-review.md)

## Project structure

- sim/index.html — self-contained runnable simulation.
- 10-workbench-review.md — model selection, physical assumptions, primitive selection and acceptance criteria.
- 01-workbench-intake.md — original intake, retained for provenance.

Project 01 is independent and unchanged.
