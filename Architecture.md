# Architecture

```
cmd/autobahn        entrypoint and flags
tools/demogen       builds the media: GIFs and contact sheets
tools/eval          scores the autopilot across many cities, headlessly, and the gate
internal/mathx      ground-plane vectors, oriented boxes, units
internal/city       procedural layout: roads, lanes, junctions, signs, buildings, maps, hills, parking
internal/sim        vehicle dynamics, traffic, styles, police, ambulances, signals, the judge
internal/vision     detection classes, camera and mirror models, the pixel scanner  (pure)
internal/annotate   lays out and rasterises the boxes, weather included  (renderer-free)
internal/autopilot  the camera-driven driver  (imports vision, nothing else)
internal/audio      synthesised engine, siren, tyres, horn, weather and night sounds
internal/game       rendering, HUD, input, menus, career, and the driving modes
internal/weather    the sky at a moment: a function of the seed and the clock
internal/works      roadworks and diversions, on a timetable
internal/job        the jobs framework: the board, goals, pay rules, drop-off
internal/taxi       fares, rush fares and couriers
internal/race       checkpoint races, rivals, drift scoring
internal/emergency  hospitals, stations and fire sites, and the call-out jobs
internal/night      evening events: where, when, and what they do to traffic
internal/pack       the base game and the packs, and what banked bounty unlocks
internal/shop       prices for cars and paints, and what a player may buy
internal/feats      achievements (pure)
internal/scenario   challenges and the autopilot's ghost scores
internal/custom     custom maps: sliders, share codes, saved presets
```

`sim` does not import raylib, so the simulation steps headlessly under test.

## Testing

```sh
just test
just boundary   # prove the autopilot cannot reach simulation state
just eval       # score the autopilot across many cities
just gate       # eval with a pass mark, on every map
just ci         # lint + test + build + boundary + gate, which is what CI runs
```

`just boundary` fails if `internal/autopilot` depends on `sim`, `city`, `game`,
`annotate` or `weather`. The gate is five sweeps, each of which exits non-zero if
the mean penalty goes over 12 points:

```
tools/eval -map all -seeds 24 -seconds 60 -max-points 12 -ambulances 2
tools/eval -map all -seeds 48 -seconds 60 -max-points 12 -works dense
tools/eval -map all -seeds 24 -seconds 60 -max-points 12 -weather fog,storm
tools/eval -map all -seeds 24 -seconds 60 -max-points 12 -events on
tools/eval -map custom:edge -seeds 24 -seconds 60 -max-points 12
```

That is: with ambulances going about on calls, under dense roadworks, in fog and
storm, with night events on, and on the hardest custom map the ranges allow. CI
runs on every push and fails if the autopilot gets worse anywhere. `just race`
runs the tests with the race detector, and `just bench` the benchmarks.

`just lint` needs a golangci-lint built against the Go toolchain in `go.mod`;
`go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest` under
the right toolchain sorts it.

The scanner and the autopilot are pure Go and test without a GPU. The autopilot
tests build synthetic detections at known ranges and assert on behaviour: it
stops for red, and for red-and-amber; it does not stop for green; it stops for a
red whose stop line is occluded; it stops for an amber it can stop for and
commits to one it cannot; it slows for the car in front but ignores the next
lane; it steers toward the lane and reads limits from signs; and it crawls when
it cannot see the road at all.
