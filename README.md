# PetForge 3D

A phone-first browser sculpting prototype built with Three.js.

## Open the app

https://himanshusharma1053.github.io/Petforge-3D/

## Publish or update on GitHub Pages

The repository is configured to publish the root of the `main` branch using GitHub Pages. Commits to `main` are published automatically after the Pages build finishes.

## Current tools (v0.3)

- Orbit the model with one finger in Orbit mode; pinch to zoom.
- Inflate, Deflate, Smooth and Grab brushes.
- Adjustable brush radius and strength.
- Optional X-mirror brush mode.
- Quick pet-part primitives: body, head, paired ears and paired paws.
- Add sphere, duplicate and delete objects.
- Undo recent scene/brush operations.
- Save and reopen a PetForge JSON project.
- Export the current scene as a binary GLB model.

## Important limitations

This remains an early prototype, not a full Nomad Sculpt replacement. It uses fixed-resolution sphere meshes and does not have dynamic topology/remeshing, voxel remesh, subdivision controls, layers, masks, material painting, advanced selection, sculpting on arbitrary imported meshes, rigging or animation. The quick pet-part buttons add overlapping ellipsoids; they do not automatically fuse them into one watertight mesh. Brush quality and touch behaviour need testing on different phones. The project format is an early format and may change in future versions.

Three.js is loaded from jsDelivr, so an internet connection is required to load the app.

## Licensing and commercial use

PetForge's original source code is maintained in this repository. Three.js is distributed under the MIT License. Check the licence and provenance of every third-party library, model, texture, font and asset before commercial distribution. Exported geometry does not automatically grant rights to third-party assets used in a project.
