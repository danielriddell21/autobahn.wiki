# Known limitations

- A vehicle box drawn over a stop line splits it into several detections, since
  the outline is no longer connected. The autopilot takes the nearest fragment,
  which is the safe reading. It is genuine occlusion and behaves like it.
- Traffic is recycled outside a radius of the player rather than simulated
  city-wide, so the streets you are not on are empty until you reach them.
- Roads are axis-aligned, laid on a grid lattice. Junctions are square or
  roundabouts; there are no diagonals, dual carriageways or motorway slip roads.
- Pedestrians exist only as the crossings they would use.
- **Roundabouts cost the autopilot a good deal of its margin.** It was clean on
  fourteen cities in sixteen before they existed and on twelve just after, and
  the figure has fallen further as the world has grown harder still. That is the
  honest price. `just eval` shows where it stands today rather than a flattering
  number.
- **The autopilot is clean on seven cities in sixteen, not all of them.**
  The remaining failures start the same way: it loses sight of the lane, and
  being off the road makes that worse rather than better. One cause is fixed —
  the route used to keep pointing at a lane the car had already left, so the
  markers projected behind the car and it went blind. Another was the lookahead:
  markers were ordered by range, and on a ring the far side is nearer in a
  straight line than the road just ahead, so it steered across the island. The
  markers are now chained into path order first, which took clean runs on
  roundabout cities from 44% to 75%.
- Police units route greedily toward the car rather than planning a route, so
  they can commit to a turn that a shortest-path search would not. On a grid it
  rarely shows.
- There is no spike strip or stinger. Units will box you in with a roadblock,
  but the only way a pursuit ends against you is being brought to a stop.
