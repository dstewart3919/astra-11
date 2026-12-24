# ASTRA XI — Interactive WebGL 2 Kerr Black Hole Raytracer

A single self-contained ~1.7 MB HTML file (WebGL 2, zero external libraries, textures, or audio files) built over 11 iterations with GPT-6.3 Astra, plus a lightweight ~82KB mobile edition (ASTRA II Mobile).

## Live Demo
**Desktop with Flight Mode:** https://dstewart3919.github.io/astra-11/

Original source: https://github.com/runtimeterror-dev/astra-11

## Highlights
- Real-time Kerr and Schwarzschild geodesic integration (4th-order RK4 in Mino time, gravitational redshift/Doppler beaming, Einstein ring)
- Volumetric 3D accretion plasma, procedural basalt coastline with ocean reflections, low-orbit volcanic planet, and procedural Web Audio soundtrack
- Automatic resolution scaling enabled by default (plus a Performance mode in settings)
- **Flight Mode:** pilot a repulsor racer over the whole planet Nox, from the valley floor through the storm deck to low orbit and on to the black hole, without a cut
- **Into the Black Hole:** fly through the accretion disk, lose the craft part by part, cross the horizon and see the sky close behind you. No barrier, and one set of physics for picture and flight

## Flight Mode Controls
Choose **Enter Flight Mode**, or press `Enter`, in any still view that offers it.

| Action | Control |
| --- | --- |
| Accelerate, brake and reverse | `W` `S` |
| Steer | `A` `D`, or mouse |
| Aim the nose up or down | Mouse |
| Take off, climb | `Space` |
| Boost | `Shift` or left button |
| Drift (while steering), air brake, descend | `X` or right button |
| Roll | `Q` `E` |
| Cockpit view | `C` |
| Next course | `G` |
| Fly to a place, settings, exit | `Tab` or `Esc` |
| Back to the start | `R` |

A dedicated GPU is recommended. First launch of flight mode takes around 30 seconds for shader compilation.

## Original Credits
Built with GPT-6.3 Astra, turned into playable flight by Claude Opus 5.6. All generated through code in a single HTML file.
