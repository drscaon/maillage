# Limits and roadmap

Everything Maillage does not do or has not verified, stated plainly, and what comes next.

Part of the [Maillage](../README.md) documentation.

## Limits

- **OmniPhysics not simulated.** The OmniPhysics layer is checked for
  structure and by the OpenUSD validators, but has not been run in Isaac Sim
  (no NVIDIA GPU here); flags are not attached by their hoist corners there.
- **Not run in Isaac Lab, nor in PhysX.** Isaac Lab simulates cloth with
  Newton, and these files have not been tried in it. PhysX runs cloth on a
  GPU only.
- **Drape not measured in Newton.** Newton reads every preset (mass as the
  pack, at rest after a drop), but its VBD cloth solver gives a napkin's
  Cusick drape coefficient anywhere from 0.27 to 0.63 with the iteration
  count and time step alone, the cloth still moving after 5 s (0.49 in
  MuJoCo 4.2, 0.44 in 4.1); under XPBD the cloth stretches without bound. A
  limit of the solvers, not of the file
  ([Primvaria's Newton notes](https://github.com/drscaon/primvaria/blob/main/docs/trials/newton-cpu.md)).
- **Stiffness not calibrated.** The engine-neutral stiffness values are
  estimates from published ranges, not measurements of these fabrics. The
  areal densities come from fabric specifications; the frictions and most
  thicknesses are estimates ([Sources](sources.md)).
- **Fabrics drape alike in Blender.** Blender's bending stiffness is kept
  low for every fabric (see the [roadmap](#roadmap)): silk and denim drape
  with nearly the same coefficient there. In MuJoCo they differ (see the
  [fabric drape test](physics.md#fabric-drape-test)); use MuJoCo, or the
  engine-neutral stiffness in another shell solver, when the fabric's drape
  matters. No value is calibrated against measurements (no Kawabata or
  Cusick data behind them).
- **Flat pieces only.** No garments (sewn panels), no holes or grommets (a
  flag is pinned at its hoist corners instead), no folded or crumpled starting
  states, no wet cloth.
- **Textures are procedural.** Patterns are clean and regular; no prints,
  logos, stains or wear.

## Roadmap

1. **Stiff fabrics that drape like real ones in Blender.** In MuJoCo the
   fabrics already drape differently (see the
   [fabric drape test](physics.md#fabric-drape-test)). Blender's angular bending
   model (the only one that works on triangle meshes) becomes unstable when
   the bending stiffness is high relative to the vertex mass, as with stiff
   fabrics on fine meshes: instead of settling, the cloth keeps vibrating,
   and adding damping makes it worse. Every fabric's bending stiffness is
   therefore kept below this limit (about 0.015 × areal density for 1 cm
   edges, measured), so a 40 cm square drapes with a coefficient of
   0.35–0.42 whether it is silk or denim. Next steps: more solver steps or a
   coarser simulation mesh for stiff fabrics, quad-grid meshes with
   Blender's linear bending model, and other engines.
2. Pre-draped and crumpled states as OpenUSD variants (the drape test already
   exports draped meshes), and folded states for laundry-folding tasks.
3. A simulation run of the OmniPhysics layer in Isaac Sim, and attachments
   for pinned vertices.
4. Calibration against published fabric measurements.
5. Simple garments from sewing patterns.
