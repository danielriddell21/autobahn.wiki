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

Later versions added more classes, in plain text here: **limit 50** (the
roadtown's fast roads), **lane alongside** and **oncoming lane** (the middle of a
neighbouring lane, for changing lane and overtaking), **cone**, **barrier**,
**road closed** and **diversion** (roadworks), and **ambulance** (only while its
blue lights are on).

Every class colour has a channel at full, 255, and the lighting shader holds
every channel of the scene just short of it, so nothing in the world — light,
fog, weather, season — can land on one. An exact pixel match cannot produce a
false positive, a fact the tests check.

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

### What it can see, and what it cannot

The camera is not only the bonnet one. Three **mirror cameras** look out of the
back window and sideways from each door, covering the blind spot a real mirror
leaves, and the panel shows the boxes each of them produced in a small strip.
They are read the same way: boxes recovered from pixels. The autopilot is told
nothing of the weather or the season either. In fog it notices that the far lane
markers are no longer there and caps its speed to what it can see and stop
within; see [Weather and roadworks](Weather-and-roadworks).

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

#### Lanes and overtaking

Where a road has more than one lane each way it indicates, checks the lane
alongside and the mirrors, and moves over; on a single carriageway it can pull
out to pass a slower car, depending on its mode. The lane markers it steers by
are its own lane, so a lane change is the same steering with a sideways shift,
taken back once the markers jump across. The HUD shows `CHANGING LANE` and
`OVERTAKING`.

#### Driving modes

`M` cycles the mode while driving, `-mode` sets it, and Play, Free drive has a
style row for it when the autopilot drives. A mode changes how fast it aims for, how closely it follows, how hard
it takes a bend and how keen it is to pass:

| Mode | Drives like |
|---|---|
| normal | the reference |
| cautious | aims 15% slower, leaves big gaps, rarely overtakes |
| brisk | aims 15% faster, closes up, passes readily, may pass on a single carriageway |
| aggressive | aims 30% faster, tailgates, undertakes, and treats a stop sign as a give way when it is clear |
| getaway | ignores the posted limit and brakes late, aiming far faster than normal — it still stops for signals, signs and the car in front |

#### Roadworks and ambulances

It reads a **diversion** sign beside its road and keeps to four-fifths of its
speed for the next 150 m, stops short of a **road closed** sign it is steering
at, and gets round **cones** and **barriers** by changing lane. An ambulance with
its blue lights on is its own class: the mirrors see it coming up, and the
autopilot signals left, moves into the kerbside lane if there is room and eases
to about sixty per cent of the limit until it has gone by. That only ever takes
speed away — it never runs a signal to make room, and never overtakes an
ambulance in front.

![Stopping at a red light](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/junction.gif)

*Slowing for a red it detected, and holding at the line.*

### Scoring it

The autopilot is graded across a spread of cities, with **no display involved
at all**:

```sh
just eval                          # 12 cities, 90 simulated seconds each
just eval -seeds 40 -workers 8
```

`just gate` is the same sweep with a pass mark, on every map, and `just ci` runs
it, so a change that makes the autopilot worse anywhere fails the build. The
gate lines are listed on [Architecture](Architecture). `-map` takes a map name,
`all`, or `custom:edge`, the hardest [custom map](Custom-maps) the ranges allow.

The output reports distance, average speed, detections per frame, how often the
lane was lost, the penalty points and each kind of fault. Run it yourself rather
than trusting any figure quoted anywhere: they move as the world gets harder,
and its numbers are noisy, so judge a change over at least twenty seeds.

Nothing is short-circuited to achieve that. The annotator projects the world
into boxes, the boxes are rasterised into an image, and the scanner reads that
image back a pixel at a time — the autopilot still receives only pixels. It
works without a GPU because **the scanner matches exact class colours and never
looks at the scene behind the boxes**, so rasterising the boxes alone produces
exactly the detections a rendered frame would. `Layout` is shared by both paths,
so the two cannot drift apart.

That harness corrected the record early on: running a handful of seeds by hand
had suggested the autopilot was faultless, and across sixteen it was not. The
dominant failure it pinned down was losing sight of the lane, which accounts for
most of the off-road faults.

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
