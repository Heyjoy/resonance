# 响器 · RESONANCE

A real-time bronze singing bowl & Chladni eigenmode vessel in **one single HTML file** (~98 KB).
**Zero textures. Zero audio samples. Zero external dependencies.**

**Live instrument:** [https://heyjoy.github.io/resonance/](https://heyjoy.github.io/resonance/)

![RESONANCE three-act triptych: Celadon & Gold, Mercury & Cinnabar, Amber & Lapis](./og.png)

## How to play

- **Drag inside the basin** — stir the liquid and sweep 65,536 grains into curling plumes that re-crystallize along silent nodal curves.
- **Click the bronze rim** (or press `Space`) — strike the vessel with a soft mallet, launching an arc ripple and airborne dust motes.
- **Enable `声 Mute` / `吟 Bow`** (or press `M`) — hear the exact resonant partials derived from the live Bessel roots `j′(m, n)`, with doublet beating and a procedural stone-hall reverb.
- **Switch modes & materials** — 28 Bessel eigenmodes `(m, n)` via the lattice or arrow keys; 3 physical worlds (`1`–`3`):
  - **青瓷 · 泥金** — Celadon crackle glaze & 24k gold dust
  - **玄汞 · 朱砂** — Liquid mercury & cinnabar pigment
  - **琥珀 · 青金** — Smoked amber resin & lapis lazuli dust
- **Drag outside the vessel** to orbit the camera; press `R` to scatter grains.

## Architecture

Everything runs live on the GPU from the same Bessel root table `j′(m, n)` (computed in float64 via Miller's downward recurrence and uploaded as an `R32F` lookup texture):

1. **256² Ping-Pong Wave PDE** — two symplectic substeps per frame with an isotropic 9-point Laplacian and Neumann rim reflection.
2. **65,536 GPU Particles (MRT)** — driven by the smoothed acoustic potential gradient `-∇√(E² + ε)`, live wave height/energy gradients, and density-based angle-of-repose repulsion.
3. **512² `RGBA16F` Heap Density Field** — splats settled grains into self-shadowed metallic dunes with micro-facet sparkle.
4. **Full-Screen SDF Raymarching** — lathe-turned bronze rim with 120 engraved vernier ticks, parallax-refined water surface, chromatic Jacobian caustics, Voronoi ice-crackle celadon glaze, Beer-Lambert absorption, ACES Filmic tone mapping, plus 8,192 candidate 3D lofted airborne motes.
5. **Web Audio Modal Synthesizer** — 6 doublet-beating inharmonic partials + felt mallet transient + continuous bow friction resonators + procedural 2.6s stone-hall convolution reverb.

## Requirements

A modern browser with **WebGL2** and float render targets (`EXT_color_buffer_float` or `EXT_color_buffer_half_float`).
