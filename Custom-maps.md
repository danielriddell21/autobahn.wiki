# Custom maps

A custom map is one of the four presets with some of its numbers moved. Nothing
about it is a generator of its own: it is the same city asked for different
things, so it grows without end and holds to the same rules. Open it from Play, Free drive,
by choosing the Custom map card and then Edit the custom map, or drive one straight from a share code:

```sh
go run -tags x11 ./cmd/autobahn -custom AB1-...
```

`-custom` replaces `-map` and `-seed`.

## The sliders

| Row | Range |
|---|---|
| Starts from | one of the four maps |
| Seed | any number |
| Shortest block | 70 to 170 m |
| Longest block | 120 to 290 m |
| Roundabouts | 10% to 28% |
| Open ground | 10% to 42% |
| Building height | 0% to 100% |
| Main road every | 2 to 5 lines |
| Speed limits | urban or fast |
| Winding | 0 to 40 m |
| Hills | 0 to 11 m |
| Hill length | 700 to 2,600 m |
| Season | the map's own, or autumn, summer, spring, winter |
| Traffic mix | the map's own, or as in any of the four maps |
| Road grip | 70% to 100% |
| Coast | on or off |
| Weather | clear, rain, fog, storm or drift |

The ends of each range are the lowest and highest any preset uses. The hardest
combination of all, every slider at its worst at once, is what `just gate` drives
as `custom:edge`, so no range is wider than the autopilot has been shown to cope
with. Road grip is never set below what winter gives.

## Share codes

A map is its **share code**: `AB1-` and then a base-32 string of the base map,
the seed, every slider, two flags, the weather and a checksum. The editor shows
the code, copies it, pastes one in, and saves maps by name (kept as their codes
in a `customs.json` beside the settings). A bad or mistyped code is refused
rather than guessed at. Codes are frozen: a later version only appends fields, so
a code shared today keeps decoding.

## Unsupported

"Allow unsupported" lets the sliders go past those ranges. A map that does so
is flagged, and the HUD tags it **unsupported**: the autopilot has not been
measured there.

## Banks nothing

A custom map never banks anything, however it is set: no bounty, no earnings, no
achievements. With every slider free, the payout would be whatever the player
chose to make it. The base map, and the traffic of any other place it borrows,
are offered only if you have them unlocked, as in the menus.
