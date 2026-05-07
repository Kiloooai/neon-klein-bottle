# Neon Klein Bottle

Interactive 3D visualization of a Klein bottle — a non‑orientable surface with no inside/outside — rendered in neon wireframe.

![Neon Klein Bottle screenshot](https://raw.githubusercontent.com/Kiloooai/neon-klein-bottle/main/screenshot.png)

## What It Does

A Klein bottle is a mathematical surface that, like a Möbius strip, has only one side. Unlike a Möbius strip, it has no edge and cannot be embedded in 3D without self‑intersecting. This neon version draws the classic “figure‑8” immersion as a wireframe mesh:

- Rotating 3‑D wireframe with adjustable resolution
- Mouse drag to orbit the camera, scroll to zoom
- Twist and tube radius sliders reshape the bottle
- Glow and hue controls for neon aesthetics
- Auto‑rotation with adjustable speed

## Controls

| Slider | Purpose |
|--------|---------|
| U segments | Longitudinal resolution (affects smoothness) |
| V segments | Tubular cross‑section resolution |
| Rotation speed | Auto‑spin rate about the vertical axis |
| Glow | Neon bloom intensity |
| Base hue | Starting color hue (0–360) |
| Tube radius | Thickness of the bottle’s tube |
| Neck factor | Controls narrowing at the neck (lower = tighter) |

Buttons:

- **Reset Camera** — return to default view
- **Pause Rotation** — stop auto‑spin

## Interactions

- **Drag** — rotate the camera around the bottle
- **Scroll** — zoom in/out

## Technical Notes

Surface parameterization (figure‑8 immersion):

```
u ∈ [0, 2π], v ∈ [0, 2π]
term = 2 + k·(cos(u/2)·sin(v) − sin(u/2)·sin(2v))
x = term · cos(u)
y = term · sin(u)
z = k·(sin(u/2)·sin(v) + cos(u/2)·sin(2v))
```

where `k` is the neck factor (default 1). The entire surface is scaled to fit the screen.

Vertices are generated on parameter change; edges are drawn as a grid of lines along the u and v directions. A global Y‑axis spin applied each frame gives the auto‑rotation effect. Perspective projection uses a simple pinhole camera model.

## Credits

Part of the Neon build rotation — original, fun, browser‑based toys made with neon aesthetics.

Built and pushed to GitHub: https://github.com/Kiloooai/neon-klein-bottle
