# USS Enterprise CV-6 · Interactive 3D

An interactive WebGL viewer for a 3D model of USS Enterprise (CV-6), generated with the
[Tripo3D](https://platform.tripo3d.ai) `image_to_model` API from the ship's 1945 Puget Sound
photograph, rendered with three.js.

**Live: https://flanker.github.io/uss-enterprise-cv6/**

- Single self-contained `index.html` — the quantized GLB (290k triangles, 7.6 MB) is inlined as base64
- Drag to orbit, scroll to zoom; toggles for auto-rotate, wireframe, grid
- Light/dark theme aware

The mesh is an AI reconstruction, not a survey drawing: proportions follow the photograph,
small fittings are invented, and the port side mirrors what the camera saw.
