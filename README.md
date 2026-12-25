# Eidolon: What Does One Mesh Look Like Across Seven Garment Stages?

A digital couture and material physics atelier: a single plane mesh carries a garment through Thread, Pattern, Panel, Seam, Drape, Silhouette and Runway with one vertex shader, and switching fabric swatches changes both color and drape physics, not just a tint.

- Live demo: https://mrrishit909.github.io/projects/eidolon/demo/
- Case study: https://mrrishit909.github.io/projects/eidolon/

## What is real and what is not

Everything is synthetic: the four fabric swatches and atelier notes come from a seeded generator, and the drape is a closed-form shader function, not a real cloth solver. Not built: a real physics-based cloth simulation (Rapier or otherwise), Houdini, Marvelous Designer, auth.

## What is in the repository

One repository with the whole pipeline.
- A scripted asset: `model/build.py` builds a dress-form mannequin and a thread spool, exports GLBs, renders a poster.
- A domain model: wrap amount, drape amount (fabric-stiffness-aware) and runway walk phase, all pure functions of one timeline value, unit-tested.
- A browser runtime where the garment is one `PlaneGeometry` whose vertex shader mixes between a flat pattern layout and a body-wrapped layout, adds a stiffness-aware sag, and pulls the panel halves together as the seam approaches - entirely via shader uniforms, no geometry swap.
- An intro that sews a thread into a seam, grows the fabric, drapes it around an invisible body, turns the model once, and explodes it back into pattern pieces before handing off to the atelier.
- Fallbacks: poster for no WebGL, static keyframes for reduced motion.

## Stack

- Blender 4.5 (Python, headless)
- glTF / GLB
- TypeScript
- Next.js 16 (static export)
- React Three Fiber / three.js
- GLSL garment deformation shader
- GSAP
- Node (http + ws)
- OpenAPI 3.1
- Playwright
- 10 unit/API tests, 19 e2e tests

## Run it

Needs Node 24.

```
npm ci
npm run seed        # writes the seeded synthetic data
npm run typecheck
npm test            # unit and API tests
npm run build       # static export of the web app
npm run e2e         # Playwright, needs a build
```

`npm run model` rebuilds the 3D assets with Blender 4.5 in the background; the script expects Blender at `~/Applications/Blender.app`.

`apps/api` serves the same data over HTTP and WebSocket for a future server deployment; the public demo is static and does not use it.

## Documents

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/asset-contract.md`](docs/asset-contract.md)
- [`docs/performance-report.md`](docs/performance-report.md)
- [`docs/qa-report.md`](docs/qa-report.md)
