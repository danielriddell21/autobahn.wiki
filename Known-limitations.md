# Known limitations

## Loose ends from v1.8

- **Racing rivals are computed finish times, not real cars.** You are placed by
  where your time falls among theirs. Real rivals need a simulation API that
  routes an agent through a list of checkpoints.
- **Emergency stations and fire sites are placeholders.** They have a sign at the
  kerb, but no real incident at them.
- **Ambulances in ordinary traffic are not switched on by the game itself.** The
  simulation can put them on the road (`Config.Ambulances`, and `-ambulances` on
  `tools/eval`, which the gate drives), but the game's own options never set a
  count.
- **Jobs are not synced in co-op**, and `J` is ignored there.
- **The challenge goal "escape at three stars" is not done.** It needs the
  wanted-level model; today's goals are the sprint and the no-fault run.
- **Prices and pay are provisional.** The new cars' prices and what the jobs pay
  need tuning against each other.
- **The new screens, the weather rendering and the pack visuals and audio have
  been tested headlessly, not played.**

## The world

- Traffic is recycled outside a radius of the player rather than simulated
  city-wide, so the streets you are not on are empty until you reach them.
- Pedestrians exist only as the crossings they would use, and a night event's
  crowd is a sound and a slower road, not people.
- Roads are planned on a grid. The seatown, village and roadtown bend and climb
  on top of it, but the plan underneath is still a grid.
- The weather and the roadworks are worked out from the seed and the clock, which
  is what keeps them the same for everyone, and means there is no way to ask for
  works in the game itself: only the gate and the challenges set their level.

## The autopilot

- **Roundabouts cost it a good deal of its margin.** A roundabout between two dual
  carriageways is where it comes to grief, which is why the roadtown is nearly all
  traffic lights and the village nearly all give ways. `just eval` shows where it
  stands today rather than a flattering number.
- **It is not faultless.** The usual failure is losing sight of the lane, and being
  off the road makes that worse rather than better.
- A vehicle box drawn over a stop line splits it into several detections, since
  the outline is no longer connected. It takes the nearest fragment, which is the
  safe reading; it is genuine occlusion and behaves like it.
- Hills are long and low on purpose. The autopilot ranges things from how far down
  the picture they sit, so a road that curves steeply up or down between it and
  the thing it is judging throws it.

## The police

- Units route greedily toward the car rather than planning a route, so they can
  commit to a turn that a shortest-path search would not. On a grid it rarely
  shows.
- There is no spike strip or stinger. Units will box you in with a roadblock, but
  the only way a pursuit ends against you is being brought to a stop.
