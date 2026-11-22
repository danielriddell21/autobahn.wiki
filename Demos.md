# Demos

The GIFs and contact sheets above are generated, not hand-captured:

```sh
just demo                 # build everything into docs/media
just demo-list            # what it can build
just demo -only vision    # just one
```

Nothing is staged. Each clip drives a real session through the same game loop
the player runs, with the autopilot at the wheel, so the media cannot drift away
from what the code does. The junction and police clips in particular do not seek a
timestamp — one runs until the autopilot is genuinely slowing for a signal, the
other until units are actually in pursuit, and each starts recording there.
That is what crucible's `demo.Clip` Ready gate is for.

| | |
|---|---|
| `drive.gif` | the autopilot driving, chase camera |
| `vision.gif` | the annotated feed on its own |
| `junction.gif` | opens when the AI starts braking for a red |
| `police.gif` | a pursuit, opening when units are actually chasing |
| `city.png` | four seeds from above |
| `cameras.png` | the three viewpoints on one scene |
| `maps.png` | every map from the driver's seat, each in its season |
| `garage.png` | every car the garage offers, each in its own paint |

![Four generated cities](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/city.png)

*Four seeds, same overhead view: block sizes, parks and road classes all vary.*

The GIF palette is built with `demo.Ramp` from the game's own colours plus the
vision classes, so the saturated detection boxes survive quantisation intact.

Because the scene is drawn on the GPU, `demogen` needs a display. On a headless
machine run it under xvfb:

```sh
xvfb-run -a just demo
```
