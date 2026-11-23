# Chasing

You can be the one doing the chasing. Set it up from Play, under
Multiplayer, or with the flags below. Two people can also be on the same
side: see [Co-op](Co-op).

On your own it needs no network at all — the other driver is the AI:

```sh
go run -tags x11 ./cmd/autobahn -chase
```

You drive a marked unit and the camera-only autopilot runs from you. It is the
same autopilot, still seeing nothing but its own camera feed, still judged by
the same judge — now with someone actively trying to stop it. Two minutes and
it has got away; catch it stopped and you have it.

### Two players, over the network

Under Play, Multiplayer, **Host a game** picks what a hosted game is, with left and
right: *Chase*, *Co-op: two cars* or *Co-op: one car*. `-play chase|coop|coop-car`
does the same from the command line, and **Join a game** asks for the host's
address (port 7777 is assumed). The lobby that follows shows the host's LAN address
to tell the other player, not the wildcard it listens on, and Copy copies that. The joining player builds the world the host built, whatever their own
settings say, and takes the host's clock, time of day and weather from it.
In a network game `Esc` leaves the game rather than pausing it, because a host
that stops simulating would strand the other player.

For two people, one machine hosts and owns the simulation; the other joins and
drives a marked police unit.

```sh
go run -tags x11 ./cmd/autobahn -host :7777              # you run
go run -tags x11 ./cmd/autobahn -join hostname:7777      # they chase
```

The runner has two minutes to stay free. The police win by stopping them — the
same test the AI units are held to, a unit alongside and the car pulled up.

**Only moving things cross the wire.** The city comes from a seed, so both ends
build precisely the same streets, buildings, signals and traffic from the same
number and never mention them again. What is left is a few dozen poses and a
clock, which is small enough to send whole twenty times a second rather than
bothering with deltas. The clock is what keeps every traffic light showing the
same aspect at both ends without either machine simulating the other's timers.

The host is the authority and the joining player sends nothing but controls.
There is no prediction and no rollback: this is two cars in a chase, and a
little lag on the police car behind you is not worth that machinery. Remote
cars are eased toward each snapshot rather than snapped to it, because twenty
updates a second drawn at sixty frames judders badly otherwise.

If nobody joins, the police unit simply goes back to the simulation and the
chase carries on without them.
