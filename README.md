# orbit_camera.entpkg

Smooth orbit, pan, zoom, and free-glide 3D camera with numbered viewpoint presets (`1..8`), driven by [`controls.entpkg`](https://github.com/Fynn-3D/entelechy/tree/main/packages/controls.entpkg) across pointer, keyboard, and gamepad inputs.

## Installation

Clone directly into your local Entelechy package shelf and point `ENTELECHY_PACKAGES` at the shelf directory:

```sh
git clone https://github.com/entpkg/orbit_camera.entpkg
export ENTELECHY_PACKAGES="$PWD"
```

Reference it by name from any `.esn` scene or `.ent` document:

```text
use "orbit_camera.entpkg";
```

## Dependencies

Depends only on Entelechy's built-in atom packages (`geometry.entpkg`, `controls.entpkg`).

## What It Provides

### Drop-in Sub-Graph (`graphs/orbit.esn`)
- **Inputs**: `actions: Rows<ActionBinding>`, `presets: Rows<CameraPreset>`
- **Parameters**: `target`, `yaw`, `pitch`, `distance`, `focal`, `auto_drift`, `walk_speed`
- **Outputs**: `lens: Rows<Lens>`, `state: Rows<OrbitCamera>`, `pointer_state: Rows<PointerControls>`, `controls_state: Rows<ActionControls>`

### Kernels & Types (`kernels/orbit.ent`)
- **Types**: `OrbitCamera`, `CameraPreset`
- **Kernels**: `orbit_camera.start@1`, `orbit_camera.step@1`, `orbit_camera.lens@1`

## Controls

- **Left-drag**: Orbit around target
- **Right-drag / Middle-drag**: Pan
- **Scroll wheel / Zoom action**: Zoom in / out
- **`WASD` / Left stick**: Camera-relative horizontal glide (`Q` / `E` lower / raise, action `0` sprint boost)
- **Keys `1..8`**: Smooth transition to authored `presets` rows
- **Action `2`**: Toggle gentle `auto_drift` orbit

## Verification

```sh
entelechy package orbit_camera.entpkg
entelechy replay orbit_camera.entpkg/tests/orbit.replay --backend jit
```

## License

MIT — see [LICENSE](LICENSE).
