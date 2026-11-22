# Weather and roadworks

Both are worked out from the seed and the clock and stored nowhere, so the
player, the traffic, the camera and a second player on the other end of a
[network game](Chasing) are all told the same thing.

## Weather

Four kinds, as `-weather` reads them, plus `drift`:

| | Grip | Sight | Notes |
|---|---|---|---|
| `clear` | full | unlimited | |
| `rain` | 85% | 75 m | wet roads, rain falling, some wind |
| `fog` | full | 45 m | damp, not slick |
| `storm` | 75% | 55 m | rain, strong wind, thunder after the lightning |
| `drift` | | | the weather changes on its own through spells a seed gives it |

A spell lasts four to eight minutes of game time and fades into the next over
forty-five seconds, so nothing jumps. How likely each kind is depends on the
season: summer has the storms and autumn the fog. In winter what falls is
sleet, and a storm has no lightning.

The stored setting drifts by default, and the settings screen has a Weather row;
`-weather` overrides it for one run.

**It changes what the autopilot sees, not what it is told.** Past the weather's
sight nothing is boxed; in the last of it things come and go from frame to
frame; and in rain far boxes shake a little. The live window and the headless
harness lose the same ones. The autopilot never imports the weather: it notices
that the far lane markers have gone and holds its speed to what it can see and
stop within. Traffic drives to the grip too. `just gate` runs a sweep under fog
and storm on every map.

## Roadworks and diversions

Streets are dug up and put back on a fixed timetable. Which streets are shut at a
given moment is a function of the seed, the street and the clock, so a street
reached from the north an hour in is shut exactly when it would have been
reached from the south at the start.

| Kind of closure | What it looks like |
|---|---|
| a street | a barrier across each lane at its mouth and a **road closed** sign; what is already in it can leave |
| a lane | the kerbside lane of an arterial coned off for part of its length; traffic merges |

A closure runs through three phases. The signs go up first, with the cones and
barriers not yet solid; a minute later they are solid, which is long enough for
traffic to have found another way. Closures last fifteen minutes before the dice
are rolled again for a street. **Diversion** signs warn of the works ahead.

Traffic, and the route the navigation plans, keep out of closed streets. The autopilot reads
the same signs and cones through its camera, as described on
[The autopilot](The-autopilot): it eases off after a diversion sign, stops short
of a road closed sign, and changes lane round cones.

How much is dug up depends on the map and defaults to normal. There is no
setting or flag for it in the game; `tools/eval -works off|normal|dense`
and a challenge's own rules do, and the gate drives a dense sweep.
