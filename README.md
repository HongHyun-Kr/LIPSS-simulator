# LIPSS Pulse Lab (Demo)

> **Demo version — work in progress.** The physics model and its validation are not complete. Results are for exploration only and should not be used for quantitative conclusions.

Per-pulse multiphysics simulator for laser-induced periodic surface structures (LIPSS) on a 47 nm a-Si film irradiated by a 355 nm, 12 ns UV laser.

## Run
Open `index.html` in a browser. It is a single self-contained file with no build step or server.

## Model (x–z cross-section, periodic in x)
1. Optics: TM oblique-incidence TMM + RCWA (linear-response kernel or full-profile RCWA)
2. Heat: enthalpy method, ADI
3. Phase change: melting, vertical/lateral growth, nucleation, grain tracking
4. Surface flow: thin-film lubrication (capillary, thermal Marangoni, freezing expansion)
5. FNO surrogate (optional)

## Known limitations
- Out-of-range states (film rupture, T above the Si boiling point, absorbed > incident energy, flow sub-cycling failure, non-finite values) stop the run. Later pulses are not reported.
- Multi-pulse results near the full-melt threshold are sensitive to the time step (default 0.2 ns is not converged there).
- Fluence is on the model's own scale (poly-Si full melt ≈ 198 mJ/cm²), not the experimental scale.
- The film is lumped through its thickness. The liquid layer and grain colors in the cross-section are visualization, not a depth-resolved melt front.
