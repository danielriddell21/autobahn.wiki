# Co-op

Two people on one team, against the same police. Like a [chase](Chasing) it
needs the network: one machine hosts and simulates for both, and the other joins.

```sh
go run -tags x11 ./cmd/autobahn -host :7777 -play coop
go run -tags x11 ./cmd/autobahn -join hostname:7777
```

`-play` says what a hosted game is: `chase` (the default), `coop` or `coop-car`.
Under Play, Multiplayer, **Host a game** cycles through *Chase*, *Co-op: two cars*
and *Co-op: one car* with left and right, and the lobby takes it from there. The
joining player builds whatever the host built, whatever their own settings say.

## Two cars

Each player drives a car of their own. The host's is the runner and the joiner's
is a second car in the same world; each sees it from their own car with the usual
cameras, speedometer and minimap, and a **PARTNER** marker floats over the other
car with its distance (it turns amber past 150 m). Either player can hand their
own car to the autopilot with `Tab`.

## One car

Two players in one car. The host sits in the **wheel** seat and steers and works
the handbrake. The joiner sits in the **pedals** seat and works the throttle,
brake, reverse, nitrous and the indicators. If one player is missing, only their
half goes dead: a missing pedal player leaves the car coasting, a missing driver
leaves it going straight. Nobody can take the wheel of a car two people share, so
`Tab` is refused.

## What counts

Both players bank the whole of what the team earned, and a pursuit counts toward
the [packs](Packs-and-garage) only if neither player's autopilot had a hand in
it. Only moving things cross the wire, as in a chase, and the host is the
authority.

[Jobs](Jobs-and-earnings) are not synced between the two players: `J` is ignored
in any co-op game. The [night events](Night-events) are left out of a game with
another player in it.
