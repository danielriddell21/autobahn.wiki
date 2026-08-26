# The autopilot

Press `Tab`. The car keeps driving; nothing else changes.

Every frame the game renders a second view from a bonnet-mounted camera into an
off-screen texture, and paints colour-coded boxes over everything relevant — one
colour per class, in the style of a security camera running object detection.
That image is then **read back a pixel at a time** and the boxes are recovered by
flood-filling runs of each exact class colour. The result is a list of
detections: a class and a rectangle. That is all the autopilot ever receives.

The panel in the corner is not a visualisation of the AI's state. It is the
actual image being scanned. What you see is what it gets.

![The annotated camera feed](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/vision.gif)

*The feed on its own: boxes tracking traffic, signals and the lane ahead.*

### The classes

| | | | |
|---|---|---|---|
| 🟥 vehicle | 💗 police | 🟪 light: red | 🌸 light: red+amber |
| 🟧 light: amber | 🟩 light: green | 🟨 stop | 🩵 give way |
| 🟦 lane | 🟢 lane (alt) | 🔵 limit 20 | 🩵 limit 30 |
| 🟣 limit 40 | 🟩 stop line | | |

Every class colour is a fully saturated combination of 0, 128 and 255. Nothing
in the world's palette uses one, so an exact pixel match cannot produce a false
positive — a fact the tests check.

Consecutive lane markers **alternate** between two colours. Once they are far
enough away to be a few pixels across their boxes touch, and two runs of one
colour would flood-fill into a single meaningless blob.

### What the autopilot actually knows

Being precise about this, because it is the whole point:

- **From pixels**: every vehicle, signal, sign, stop line and lane marker, as a
  class and a screen rectangle. Range comes from where a box's bottom edge
  falls, intersected with the road plane — or, for a signal, with its known
  mounting height. Bearing comes from the column.
- **From odometry**: its own road speed. Every real car has this.
- **From navigation**: which way to turn at the next junction. That is a satnav
  decision, not a perception one. It reaches the autopilot *through the camera*
  as the lane markers it must still visually track.
- **Nothing else.** It cannot read the simulation.

That last claim is enforced by the compiler, not by good intentions. Package
`autopilot` imports `vision` and nothing else from this project, and `vision` is
pure — it depends only on the standard library and `mathx`. The annotator, which
does know about the world, lives in a separate package that the autopilot cannot
reach:

```sh
just boundary
# github.com/danielriddell21/autobahn/internal/mathx
# github.com/danielriddell21/autobahn/internal/vision
# github.com/danielriddell21/autobahn/internal/autopilot
# OK: autopilot sees only vision and mathx
```

### How it drives

Pure pursuit on the lane markers for steering; a target-speed governor feeding
throttle and brake for everything else. It obeys the tightest constraint among
the speed limit it last read, the curvature ahead, the car in front, and any
junction it can see.

Three behaviours exist because the naive version got caught out, and each is a
fix for a failure that actually happened during testing:

- **Signals are ranged directly** off their mounting height, because the stop
  line painted at their feet is routinely hidden by the car waiting on it.
- **A stop line is dead-reckoned** on odometry once it leaves view, so it
  survives occlusion and the final metres where it drops below the lens.
- **Junctions are approached at a speed the car can stop from** unless green is
  actually confirmed. Without this it would arrive at a green light too fast to
  stop when it changed — the dilemma zone — and run the red.

Amber means stop unless stopping would be unsafe, which is the rule as written.

![Stopping at a red light](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/junction.gif)

*Slowing for a red it detected, and holding at the line.*

### Scoring it

The autopilot is graded across a spread of cities, with **no display involved
at all**:

```sh
just eval                          # 12 cities, 90 simulated seconds each
just eval -seeds 40 -workers 8
```

CI runs a wider, shorter sweep and fails the build if the mean penalty climbs:

```sh
go run ./tools/eval -seeds 16 -seconds 60 -max-points 40
```

```
seed  distance  avg mph  det/frame  no lane  points  faults
1     194 m     7        16.4       0%       0       0
2     141 m     5        4.7        69%      40      2
...
16 cities, 44% clean (7 of 16)
mean 292 m at 11 mph, 26.2 penalty points, 1.19 faults
lane lost on 11.4% of frames
  OFF ROAD         12
  COLLISION        4
  RAN RED LIGHT    3
```

A sweep this size takes a few seconds. Run it yourself rather than trusting the
figures above — they move as the world gets harder.

Nothing is short-circuited to achieve that. The annotator projects the world
into boxes, the boxes are rasterised into an image, and the scanner reads that
image back a pixel at a time — the autopilot still receives only pixels. It
works without a GPU because **the scanner matches exact class colours and never
looks at the scene behind the boxes**, so rasterising the boxes alone produces
exactly the detections a rendered frame would. `Layout` is shared by both paths,
so the two cannot drift apart.

That harness immediately corrected the record. Running a handful of seeds by
hand had suggested the autopilot was faultless; across sixteen it is clean on
seven. It also pinned the dominant failure — losing sight of the lane, which
accounts for most of the off-road faults — and one fix for it, described under
known limitations below.

### Seeing a single run

```sh
just soak 1800     # drive headlessly, then print a summary
```

```
--- autopilot session ---
  drove      342 m in 36 s (avg 21 mph over 2000 frames)
  perception 30.3 detections/frame, saw lane markers to 72 m
  penalty    0 points from 0 faults
```

`-record drive.gif` captures the drive. `-debugvision` prints the camera's range
estimates against the simulation's ground truth, which is how the camera model
was validated: **15.0 m estimated against 16.2 m actual**, from pixels alone.
