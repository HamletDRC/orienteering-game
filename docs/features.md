# Orienteering game features

## Status

Initial product direction agreed through discussion. Confirmed requirements,
proposed implementations, and open decisions are distinguished below.

Development is paused for collaborative planning. The existing Unity experiment
is preserved, but engine selection is open again: fast iteration is a priority,
and Unity has not yet demonstrated the desired development workflow.

## Vision

A first-person, immersive orienteering game set in believable Swiss forests.
The player navigates real-world terrain using a map, compass, and observation.
The experience should help develop transferable real-world orienteering skills.

The Forest, Sons of the Forest, and Green Hell are references for forest
atmosphere and immersion, not requirements to reproduce their assets or systems.
Comparable visual quality is an aspiration, not a prototype acceptance criterion.

## Confirmed requirements

### Navigation and courses

- Authentic map-and-compass navigation, with finding controls as the core activity.
- Getting lost is a legitimate outcome; navigation should not be made easy.
- No automatic live position marker or waypoint guidance in the core experience.
- Timed courses, with results shown afterward.
- Map reading must become more difficult during full sprinting.
- Difficulty should come from interpreting the terrain, not inaccurate world
  features or arbitrarily unreadable graphics.

### Movement and physical effort

- First-person walking and running, including full sprinting.
- Explicit player control over movement technique, including high-stepping and
  careful movement; the character must not automatically choose a safe gait.
- Faster running and steep uphill travel increase energy expenditure.
- Deep vegetation requires appropriate movement technique; moving through it
  carelessly can cause a fall.
- Falls cost energy.
- Energy and pacing are meaningful parts of completing a course.

### Physical feedback

- Prefer bodily and environmental feedback over a detailed numerical HUD.
- No watch-based exertion interface.
- A vague four-state exertion indicator is acceptable; avoid a percentage bar.
- Tunnel vision at extreme effort is a candidate effect, not a final decision.

### Setting and source material

- Initial location: a forest in Basel-Land, Switzerland, outside the mountains.
- Recreate a real location rather than merely generating a generic forest.
- Paper-map scans are initially available.
- The user has permission to recreate the mapped locations.
- Mapper files or other digital map originals may become available.
- The user can potentially record reference video on location.
- Build a documented map-symbol reference using the map legend, applicable
  standards, and the user's explanations.

### Platform and performance

- Initially target a Windows desktop application on mid-range hardware.
- Prototype target: 1920 x 1080 at 60 FPS on a named mid-range reference PC.
- Ray tracing must not be required.
- Select and record the actual reference hardware before performance acceptance.

## Proposed design, subject to prototyping

### Core loop

Start a timed course, study the next leg, choose a route and pace, navigate using
terrain and compass, locate and punch the control, and continue to the finish.
Show elapsed time and course completion afterward.

### Exertion model

Explore short-term exertion and slower accumulated fatigue as internal states.
Heart-rate-like feedback is a design metaphor, not a medical simulation.
Walking or stopping should help recovery, but should not instantly erase all
consequences of sustained hard effort.

Possible visible states are comfortable, working, strained, and overextended.
State names, transitions, recovery rates, and fall penalties remain tunable.

Map handling and camera motion should make sprinting a navigation trade-off
without making the interface unusable. Any tunnel vision, camera shake, or head
bob should have accessibility controls and nonvisual feedback alternatives.

Falls should have understandable, avoidable causes. A controlled stumble may
be sufficient for the prototype; full-body ragdoll simulation is not required.

## Technical direction

- Engine selection is open. Unity was used for an initial experiment, but it is
  not an accepted engine choice.
- Evaluate fast iteration alongside rendering quality: edit-to-play turnaround,
  startup/build time, and tooling friction matter.
- If Unity is retained, HDRP remains a rendering candidate subject to a
  representative forest benchmark; it is not a requirement for other engines.
- Consider swisstopo elevation and landscape data for terrain reconstruction.
- Align the scanned map with geographic data; manually verify critical features.
- Use reference video for appearance and sightlines, not as a substitute for
  measured elevation or map alignment.
- Keep data provenance, permissions, attribution, and conversion steps recorded.

## First playable prototype

A short timed course and a small representative real-world forest patch.
Prefer using the same area for both; synthetic test terrain may support early
mechanical experiments but does not satisfy real-location acceptance.

The prototype must demonstrate trustworthy map/world alignment, meaningful
pacing and gait choices, control punching and results, readable forest terrain,
and measured Windows-build performance.

## Outside the first prototype

- Crafting, hunger, enemies, and story missions.
- A large open world or multiple fully produced locations.
- Dynamic weather and a full day/night system.
- Automated interpretation of scanned map symbols.
- Long-term progression, unlocks, and campaign structure.
- A detailed physiological simulation or full-body ragdoll system.

These exclusions bound the prototype; they are not permanent product decisions.

## Open decisions

- Exact forest, map boundary, map edition, scale, contour interval, and data dates.
- Reference PC specification and development-machine capabilities.
- Engine and iteration workflow, render pipeline, asset selection, and budget.
- Input bindings, precise gait controls, compass handling, and map interactions.
- Effort and fatigue behavior, fall conditions, and feedback presentation.
- Numerical map-alignment tolerances, derived from source precision and gameplay.
- Long-term progression and course variety.

## Working conventions

Use Research -> Plan -> Implement, with multiple agents where separate,
substantial workstreams justify them. Keep shared configuration in the
repository where possible, rather than only in local session state.

Documents belong in `docs`, architecture decision records in `docs/adrs`, and
implementation plans in `docs/plans`.

## Research references

- Unity HDRP environment capabilities:
  https://unity.com/blog/lighting-and-environments-hdrp-updates-unity-6
- swisstopo bare-earth elevation:
  https://www.swisstopo.admin.ch/en/height-model-swissalti3d
- swisstopo landscape features:
  https://www.swisstopo.admin.ch/en/landscape-model-swisstlm3d
- swisstopo open-data terms, including required source attribution:
  https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices
