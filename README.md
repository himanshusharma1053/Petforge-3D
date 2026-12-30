# PetForge 3D
Phone-first browser sculpting prototype. Built with Three.js.

## Publish on Android
1. Upload `index.html` to the repository root.
2. Open Settings → Pages.
3. Choose Deploy from a branch → `main` → `/(root)`.
4. Open the Pages URL in Chrome.

## Prototype controls
Select rotates the view; pinch zooms. Inflate, Deflate, Smooth and Grab modify sphere vertices. Export GLB downloads the current scene.

## Limitations
This is an early proof of concept, not a Nomad Sculpt replacement. It has no dynamic topology/remeshing, symmetry, layers, masking, robust multi-object selection, persistent project save, rigging or animation. The brush operations are basic vertex edits and need more testing on mobile devices. Three.js is loaded from jsDelivr, so internet access is required.

## Licensing
PetForge starter code is original. Three.js is MIT licensed. Keep upstream notices and verify rights for all future models, textures and other assets before commercial distribution.
