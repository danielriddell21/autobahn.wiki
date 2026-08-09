# Architecture

```
cmd/autobahn        entrypoint and flags
tools/demogen       builds the README's GIFs and contact sheets
tools/eval          scores the autopilot across many cities, headlessly
internal/mathx      ground-plane vectors, oriented boxes, units
internal/city       procedural layout: roads, lanes, junctions, signs, buildings
internal/sim        vehicle dynamics, traffic, styles, police, signals, the judge
internal/vision     detection classes, camera model, the pixel scanner  (pure)
internal/annotate   lays out and rasterises the boxes  (renderer-free)
internal/autopilot  the camera-driven driver  (imports vision, nothing else)
internal/netplay    the wire protocol for a two-player chase
internal/audio      synthesised engine, siren, tyres and impacts
internal/game       rendering, HUD, input, and the driving modes
```

`sim` does not import raylib, so the simulation steps headlessly under test.

## Testing

```sh
just test
just boundary   # prove the autopilot cannot reach simulation state
just eval       # score the autopilot across many cities
just ci         # everything, which is what CI runs
```

CI runs on every push: build, vet, race-enabled tests, the boundary check, and
an evaluation across sixteen cities that fails if the autopilot starts breaking
noticeably more rules than it does today.

`just lint` needs a golangci-lint built against Go 1.26; a binary built against
1.25 refuses the target outright. `go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest`
under the right toolchain sorts it. Seven complexity findings remain, all of
them long functions in the renderer and the simulation rather than defects, and
they are left visible rather than silenced by loosening the threshold.

The scanner and the autopilot are pure Go and test without a GPU. The autopilot
tests build synthetic detections at known ranges and assert on behaviour: it
stops for red, and for red-and-amber; it does not stop for green; it stops for a
red whose stop line is occluded; it stops for an amber it can stop for and
commits to one it cannot; it slows for the car in front but ignores the next
lane; it steers toward the lane and reads limits from signs; and it crawls when
it cannot see the road at all.
