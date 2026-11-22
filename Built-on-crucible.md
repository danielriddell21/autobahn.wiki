# Built on crucible

This game is a raylib app, so the Ebiten-facing half of
[crucible](https://github.com/danielriddell21/crucible) (`window`,
`menu/ebiteninput`, `camera`) does not apply. Everything display-free does,
and is used — including `menu` itself, which was split so a raylib front-end
could share the family's menus:

| Package | Used for |
|---|---|
| `rng` | Every random draw. Layout, traffic, signal offsets and routing each take a named stream, so adding one system never disturbs another's sequence. |
| `ring` | The infraction history, bounded so a long session cannot grow it without end. |
| `telemetry` | The judge publishes each infraction on a bus, generic over this game's own event type. Both the HUD and the police subscribe to it, which is how an offence becomes a pursuit without the two knowing about each other. |
| `hud` + `status` | Those events become the on-screen fault toast, wired judge → bus → status source → overlay. |
| `keymap` | The controls panel, wrapped to the available width. |
| `paint` | Colour dimming for façades, roofs and brake lights. |
| `synth` | Every sound in the game: engine, siren, tyres and impacts, synthesised at startup with no audio files, and `synth.WAV` to hand them to raylib. |
| `geom` | The angle handling `mathx` builds on (`WrapPi`, `AngleDiff`, `MoveToward`, `Approach`) and rectangles; the `float32` XZ vector stays this game's own. |
| `hub` | Not used. It coordinates leader and child *windows* on one machine; this game needs two machines, which is `netplay`'s job. |
| `netplay` | The two-player chase, and co-op in two cars or one. Was this game's own `internal/netplay`; it moved into crucible, generic over the snapshot and input types, and this game supplies both. |
| `spatial` | Radius queries against an endless world — the open-plane grid, whose cells materialise only where the city has been built. |
| `menu` | The title, pause, settings and lobby screens, driven by the display-free menu model and drawn by this game's own renderer. |
| `store` | Settings, the career (bounty, earnings, cars, paints, achievements, challenge bests) and saved custom maps. Flags given explicitly on the command line outrank the stored values. |
| `worldgen` | The street plan, from its seeded grid lattice — every decision about a place is a function of where that place is, which is what lets the city grow without end. |
| `record` | `-record drive.gif` in the game, and every file `demogen` writes. Its `Add(image.Image)` is renderer-agnostic, so it works behind raylib unchanged. |
| `demo` | `tools/demogen`. `Clip` drives and captures each run, `Montage` tiles the contact sheets, `Ramp` builds the GIF palette. |

### What crucible would need to cover more

Two of these have since landed in crucible; the rest are still open, and all of
them are additive and backwards-compatible:

1. **`geom` cannot serve this game's vector math.** `Vec2` is `float64` and
   models an XY plane; a driving sim wants `float32` on the XZ ground plane with
   a heading-relative perpendicular. Hence `internal/mathx`. Adding a `Perp`
   (or `Right`) method, `WrapPi`, and an angle-lerp would cover most of the gap;
   making `Vec2` generic over the float type via a generic type alias would
   close it entirely without touching existing call sites.
2. **`geom` has no oriented-box overlap.** The separating-axis test with a
   penetration axis and depth — what any collision response needs — is in
   `mathx.OBB`. It is small, general, and would sit naturally in `geom`.
3. ~~**`menu` is the one real blocker.**~~ **Done.** The state machine was split
   from the input adapter: `menu` is now display-free and `menu/ebiteninput`
   carries the Ebiten bindings. This game drives the same menu model behind
   raylib, which is where the title, pause, settings and lobby screens come
   from.
4. ~~**`worldgen` is dungeon-shaped.**~~ **Done.** It grew a seeded grid lattice
   alongside the BSP dungeons, which is what the endless street plan is built
   on. The layout code that turns a lattice into roads, lanes and signs is
   still genuinely app-specific and stays here.

`geom` also gained `Vec3`, `WrapPi`, `AngleDiff`, `MoveToward` and `Approach`,
which covers the angle handling `mathx` was carrying. The `float32` XZ vector
and the oriented-box overlap are still this game's own.
