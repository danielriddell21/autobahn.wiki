# Built on crucible

This game is a raylib app, so the Ebiten-facing half of
[crucible](https://github.com/danielriddell21/crucible) (`window`, `menu`,
`camera`) does not apply. Everything display-free does, and is used:

| Package | Used for |
|---|---|
| `rng` | Every random draw. Layout, traffic, signal offsets and routing each take a named stream, so adding one system never disturbs another's sequence. |
| `ring` | The infraction history, bounded so a long session cannot grow it without end. |
| `telemetry` | The judge publishes each infraction on a bus, generic over this game's own event type. Both the HUD and the police subscribe to it, which is how an offence becomes a pursuit without the two knowing about each other. |
| `hud` + `status` | Those events become the on-screen fault toast, wired judge → bus → status source → overlay. |
| `keymap` | The controls panel, wrapped to the available width. |
| `paint` | Colour dimming for façades, roofs and brake lights. |
| `synth` | Every sound in the game: engine, siren, tyres and impacts, synthesised at startup with no audio files, and `synth.WAV` to hand them to raylib. |
| `hub` | Not used. It coordinates leader and child *windows* on one machine; this game needed two machines, so it has its own small netplay package instead. |
| `record` | `-record drive.gif` in the game, and every file `demogen` writes. Its `Add(image.Image)` is renderer-agnostic, so it works behind raylib unchanged. |
| `demo` | `tools/demogen`. `Clip` drives and captures each run, `Montage` tiles the contact sheets, `Ramp` builds the GIF palette. |

### What crucible would need to cover more

Answering the question directly — all of these are additive and
backwards-compatible:

1. **`geom` cannot serve this game's vector math.** `Vec2` is `float64` and
   models an XY plane; a driving sim wants `float32` on the XZ ground plane with
   a heading-relative perpendicular. Hence `internal/mathx`. Adding a `Perp`
   (or `Right`) method, `WrapPi`, and an angle-lerp would cover most of the gap;
   making `Vec2` generic over the float type via a generic type alias would
   close it entirely without touching existing call sites.
2. **`geom` has no oriented-box overlap.** The separating-axis test with a
   penetration axis and depth — what any collision response needs — is in
   `mathx.OBB`. It is small, general, and would sit naturally in `geom`.
3. **`menu` is the one real blocker.** Its model (items, selection, settings) is
   renderer-agnostic, but it imports Ebiten for input polling, so a raylib app
   cannot use any of it. Splitting the state machine from the input adapter
   would make the model reusable by any front-end, and existing callers would
   keep the same API.
4. **`worldgen` is dungeon-shaped.** BSP rooms and corridors do not describe a
   road grid. A weighted-choice and flood-fill helper is all this game would
   have borrowed, and both are already there — the layout code is genuinely
   app-specific and should stay here.
