# Camera & Interaction

```yaml
id: primsims.camera-interaction
name: Camera & Interaction
version: 1.0.0
group: engine
requires: [primsims.engine-configuration-parameters]
provides: [view-state, input-actions, picking]
```

## Responsibility
Specify camera rigs, view transforms, navigation, input mapping, selection, picking, and accessible interaction. Camera state is presentation state and must not mutate authoritative simulation state.

## Progressive decisions
1. 2D, orbit, first-person, follow, or multi-camera view.
2. World-up axis and handedness.
3. Pan, orbit, zoom, pinch, drag, and keyboard controls.
4. Selection and picking precision.
5. Mobile touch and accessibility requirements.
6. Camera constraints, smoothing, and follow behaviour.

## Configuration
- `camera.mode`: orthographic, perspective, orbit, follow, first-person.
- `camera.initialPose`: position, orientation, target.
- `camera.limits`: min/max zoom, pitch, bounds.
- `camera.smoothing`: explicit response parameters.
- `input.bindings[]`: action, device, gesture, modifiers.
- `input.touch.enabled`, `input.keyboard.enabled`.
- `picking.mode`: ray, screen-space, grid, custom.
- `selection.maxSelected`, `selection.policy`.

## Runtime contract
Emit normalized actions such as camera.pan, camera.orbit, camera.zoom, entity.select, entity.inspect, and world.focus. Do not expose raw device events to simulation systems. Convert screen coordinates through the declared viewport and camera transform.

## Outputs
View state, normalized input actions, selection events, picking results.

## Acceptance tests
- Coordinate conversion round-trips within tolerance.
- Camera controls respect declared limits.
- Touch gestures do not require hover.
- Selection does not alter model state unless a separate command is emitted.
- Resizing and device-pixel-ratio changes preserve correct picking.
