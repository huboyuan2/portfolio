# Marching Terra

**Unity · Android · Flight and combat prototype**

[Watch the English trailer with music (1:06)](https://huboyuan2.github.io/portfolio/media/marching-terra-en.mp4) · [Original MP4](https://github.com/huboyuan2/portfolio/releases/download/portfolio-games-v1/Marching-Terra-EN-Rock-Brothers.mp4) · [Download the Android playtest](https://github.com/huboyuan2/portfolio/releases/download/portfolio-games-v1/Marching-Terra-Playtest-0.2.6-arm64.apk)

[![Fly over the coast in Marching Terra](cover.jpg)](https://huboyuan2.github.io/portfolio/media/marching-terra-en.mp4)

## Gameplay

- **Étretat** — Fly through a natural sea arch, scan the cliffs for ore and fire into a vein to set off a chain reaction. In combat, break through a rock beast's armor to expose its core.
- **Deception Pass** — Protect evacuation buses as they cross two bridges. Fight off successive waves of rock beasts and intercept a giant.

## Voxel terrain and technical art

- **Destructible cliffs** — Marching Cubes turns a 3D grid of density samples into a surface. A blast changes the samples around the impact. Only affected chunks need a new mesh, and collision follows the new shape.
- **Hybrid terrain** — At Deception Pass, a heightfield covers open slopes. Voxel chunks handle formations where one height per point would lose the underside of an overhang.
- **Grass and water** — Rotor wash bends individual grass blades outward. A crater clears the grass rooted in the damaged ground. Water reflections sample a voxel representation of the coast, and foam traces the shoreline.

## Playtest

The 97 MB APK is a test-signed build for ARM64 Android devices (v0.2.6). The trailer uses English titles and the *Rock Brothers* music mix. Some gameplay shots show the Chinese interface.
