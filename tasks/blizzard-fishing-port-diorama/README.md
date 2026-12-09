# Blizzard Fishing Port Diorama Evaluation

## Task Record

- Task ID: `blizzard-fishing-port-diorama`
- Canonical candidate path: `tasks/blizzard-fishing-port-diorama/solution/`
- Candidate result report: `tasks/blizzard-fishing-port-diorama/solution/RESULTS.md`
- Prompt: [`task.md`](task.md)

## Shared Inputs

This task provides the prompt and a manual browser evaluation procedure. The deliverable is a self-contained Three.js HTML file that runs offline, with all models generated in code. Use the same pinned baseline, prompt, permissions (including access to subagents), browser, hardware, and review procedure for every candidate in a round.

## Evaluation Procedure

1. Record the full shared `main` baseline SHA and run each candidate in the isolated folder created by `scripts/runs.mjs`.
2. Open the submitted HTML on its own in a clean browser profile at `1440 × 900` with network access disabled. Check for missing or attempted external loads and console errors. Inspect the source for Three.js usage and procedural models. Record the browser and launch steps.
3. Inspect the initial view for a complete square base, a clear L-shaped quay, and a legible model silhouette. Drag to orbit and zoom in and out. Inspect the port from above and from the exposed quay and water sides. Confirm there are no people or visible UI.
4. Zoom in on the wheelhouse, fisheries cooperative warehouse, and waiting room. Inspect their furnishings and readable notices through the wheelhouse glazing, partially open shutter, and waiting-room windows. Check that frost and condensation preserve visibility.
5. Keep the scene active in the foreground for at least 90 seconds. Inspect continuous animation, time the lightning and delayed shake, and record which occasional events were observed. Mark events that did not appear in the observation window as unobserved and check their scheduling and visible effects in the implementation.
6. Record the full model identifier, harness, baseline SHA, verification steps and results, limitations, failures, and required human intervention in `RESULTS.md`.

## Review Axes

- **Composition and cutaways** — snow-covered concrete and partially frozen water occupy roughly equal portions of one square base. Examine the layered quay wall and tide marks, the transparent water section and seabed, the flooded stairs and landing, and the depth from the foreground quay to the berths, breakwaters, and lighthouse.
- **Harbor detail and narrative** — three or four moored boats, fishing gear, harbor equipment, signage, the hillside homes, and details left by people sheltering from the storm. Check the overturned umbrella, footprints, and instrument cases against the prompt.
- **Visible interiors** — distinguish the furnished wheelhouse, lit warehouse, and warm waiting room. Check the cancellation notices, frost, finger drawings, and interior lighting against the prompt.
- **Art direction** — inspect the crisp anime-style shapes, restrained outlines, cold and warm lighting, posterized reflections on broken ice and water, layered snow, and visibility through the storm. Prioritize visual quality and impact while checking that camera interaction remains usable.
- **Motion** — inspect waves, spray, ice, boats, mooring lines, wipers, snow layers, falling snowbanks, seagulls, wind-driven objects, clouds, underwater life, and the lighthouse beam. Check the roughly 20–30 second lightning interval, the one- to two-second delay before the subtle shake, and the occasional gust, flicker, umbrella, and roof-snow events against the prompt.
