# Black Hole Lens

**Live:** https://harshal-mishra.github.io/black-hole-lens/

A black hole ray-traced live in your browser. For every pixel, the GPU sends a light ray backwards from your eye and steps it through curved spacetime. Wherever that ray ends up (the horizon, the glowing accretion disk, or the sky) decides the pixel's colour. Nothing is faked with a distortion effect.

![Demo: orbit, gravity switch, photo lensing, descent to the horizon](screenshots/demo.gif)

![Black hole with lensed accretion disk](screenshots/black-hole.jpg)

## Things to try

- **Orbit it.** Drag to fly around. The far side of the disk is lifted over the top and under the bottom of the shadow by gravity, and a thin photon ring hugs the edge.
- **Drop in your own photo.** Drag any picture onto the view and watch it get wrapped around the black hole, with a mirrored second image on the far side. Hit *Save image* to keep it.
- **Descend to the horizon.** The camera sinks to 1.05 rₛ and slowly turns to look outward. The shadow grows past half your sky, the disk light blueshifts to white, and the readout shows how fast time runs compared with far away.
- **Switch the physics off.** With *Light bends* off, rays go straight and the iconic shape collapses to a flat ring around a small ball. *Doppler + redshift* off removes the bright approaching side.
- **Pick a black hole.** A 10-solar-mass stellar black hole, Sagittarius A* (4.3 million M☉) or M87* (6.5 billion M☉). Readouts update to real units: horizon size, shadow size on your sky, escape speed, tidal stretch on your body, and orbit period at the innermost stable orbit.

![Photo lensed around the black hole](screenshots/photo-lensed.jpg)

## The physics

- **Light paths.** In Schwarzschild spacetime, a photon's spatial path obeys x″ = −(3/2) h² x / r⁵ (units of rₛ, with h = |x × ẋ|). Integrated with RK4 at a step proportional to r, it gives the critical impact parameter **2.5981 rₛ**, against the exact 3√3/2 = 2.5981. Weak-field bending at b = 100 rₛ is within 1% of Einstein's 2rₛ/b.
- **Your viewpoint.** You're an observer hovering at radius r. Each ray's direction is converted from your local frame (the radial component scales by √(1 − rₛ/r)), so the shadow's angular size matches the exact formula sin α = (3√3/2)(rₛ/r)√(1 − rₛ/r). At 24 rₛ it's 12.2° across, on screen and in the readout.
- **The disk.** Thin and opaque, from the innermost stable circular orbit at 3 rₛ outward, with temperature T ∝ [(1 − √(3/r))/r³]^¼ (Shakura–Sunyaev). Each ray's frequency shift is g = 1/[uᵗ(1 − Ωλ)] for gas on circular orbits, including your own blueshift as a hovering observer. A blackbody seen with shift g is exactly a blackbody at gT, so the colours are computed, not tinted. The gas texture shears with each ring's own orbital speed Ω = √(GM/r³).
- **Diagrams.** The *How light bends* diagram runs the same integrator in 2D. The time-dilation curve is 1/√(1 − rₛ/r).

Model limits: the black hole doesn't spin (real ones do, which makes the shadow slightly lopsided), the disk is infinitely thin, and your photo sits on a screen far behind the hole.

## Built with Claude

I built this with **Claude Code** (Claude Opus 5.5) in one afternoon, as my second build for the IIT Delhi Claude Builders' Club mini-hackathon. Before writing any shader, Claude checked the light-bending integrator numerically in Node. It then used **Claude in Chrome** to look at the live render and fix what it saw:
- dialled back an over-exposed first version;
- noticed that looking straight at the hole from 1.15 rₛ is (correctly) a completely black screen, so the camera now turns outward during the descent;
- measured the shadow on screen against the formula.

## Run locally

One self-contained `index.html` using WebGL, with no libraries. Open it in a browser, or run `python3 -m http.server`.

— Harshal Mishra, IIT Delhi
