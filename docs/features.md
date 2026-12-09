# Orienteering game features

## Vision

A first-person, immersive orienteering game set in believable Swiss forests.
The player navigates real-world terrain using a map, compass, and observation.
The experience should help develop transferable real-world orienteering skills.

## Graphics

The game should render a realistic swiss forest in a hilly area. 

The forest floor is the highest visual priority because it is where players
encounter obstacles. Render roots, felled trees, plants, thorn bushes, and
other vegetation clearly. Flora and vegetation are important; animals are out
of scope. Forest sounds are not important to gameplay.

The Forest, Sons of the Forest, and Green Hell are references for forest
atmosphere and immersion, not requirements to reproduce their assets or systems.

## Gameplay

### Navigation and courses

- Authentic map-and-compass navigation, with finding controls as the core activity.
- Getting lost is a legitimate outcome; navigation should not be made easy.
- No automatic live position marker or waypoint guidance in the core experience.
- Timed courses, with results shown afterward.
- Difficulty should come from interpreting the terrain, not inaccurate world
  features or arbitrarily unreadable graphics.
- Map management is required: one most fold the map and manage the rotation of the map

### Movement and physical effort

- First-person walking and running, including full sprinting.
- Explicit player control over movement technique, including high-stepping and
  careful movement; the character must not automatically choose a safe gait.
- Faster running and steep uphill travel increase energy expenditure.
- Deep vegetation requires appropriate movement technique; moving through it
  carelessly can cause a fall.
- Player must manage high stepping over obsstacles or risk falling
- Falls cost energy.
- Energy and pacing are meaningful parts of completing a course.

### Physical feedback

- Prefer bodily and environmental feedback over a detailed numerical HUD.
- No watch-based exertion interface.
- A vague four-state exertion indicator is acceptable; avoid a percentage bar.
- Tunnel vision at extreme effort is a candidate effect, not a final decision.
- Map reading must become more difficult during full sprinting.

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

## Outside the first prototype

- Crafting, hunger, enemies, and story missions.
- A large open world or multiple fully produced locations.
- Dynamic weather and a full day/night system.
- Automated interpretation of scanned map symbols.
- Long-term progression, unlocks, and campaign structure.
- A detailed physiological simulation or full-body ragdoll system.

These exclusions bound the prototype; they are not permanent product decisions.
