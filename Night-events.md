# Night events

The night events pack (48,000 bounty, see [Packs and garage](Packs-and-garage))
adds no map and no car. Once you hold it, every map you own has events on from
dusk until one in the morning on the game's clock, with the signs going up a
quarter of an hour earlier. `T` skips ahead to the next time of day, or start
with `-time dusk` or `-time night`.

An event is a function of the seed, the place and the clock, like roadworks and
weather: the street grid is cut into super-cells of three by three cells, each
has one venue on a block, and about half of them hold an event on a given night.
Nothing is stored about a night that has passed.

| Event | Traffic nearby drives at |
|---|---|
| market | 70% of its speed |
| fireworks | 60% |
| street meet | 80%; show cars stand at the kerb and are solid |
| football crowd | 60%, round floodlit ground |

There are no people anywhere: a crowd is a sound and a slower road. A street
beside a venue can be shut, through the same mechanism as
[roadworks](Weather-and-roadworks), so traffic and the autopilot meet the same
signs and cones they always have.

Each event is sounded as you near it, a crowd murmur and the bang of fireworks;
see [Sound](Sound).

Events are left out of a challenge, whose rules and ghost are fixed, and out of
any game with another player in it, whose clock is the host's. The gate runs a
sweep with events on.
