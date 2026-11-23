# Maps and seasons

There are four places to drive, each in one season. All of them are the same
generator asked for something different — `city.ParamsFor` is the only place
their generation differs — so none of them runs out: the seatown stops at the
sea, and nothing stops anywhere else.

![Every map from the driver's seat](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/maps.png)

| Map | Season | What it is | Pack |
|---|---|---|---|
| `city` | autumn | where it began: towers, shop fronts, leaves coming down | base |
| `seatown` | summer | painted terraces, a promenade, a beach and the sea down one side | seaside escape |
| `village` | spring | stone cottages on long lanes, with hedged fields between them | village green |
| `roadtown` | winter | dual carriageways at fifty, under snow, with less grip in a bend | motorway madness |

Choose one under Play, Free drive (the map cards) or with `-map`. A map from a pack
you do not hold is not offered; see [Packs and garage](Packs-and-garage).

## One generator, four presets

A map never needs a special case in the generator. If a new place wants
something the generator cannot do, it becomes a parameter, as the coast, the
speed limits and the spacing of the main roads did. That is also what makes
[custom maps](Custom-maps) possible: they are a preset with some numbers moved.

- The **city** is a grid. Its main roads fall every third line.
- The **seatown** has short blocks of low terraces, with the front three streets
  down from the start as a proper promenade.
- The **village** has long lanes, a main road only every fifth line, and two blocks
  in five left as fields. Nearly every junction is a give way.
- The **roadtown** has every other grid line as a dual carriageway, a long way
  apart, with no side streets, and nearly every junction under lights. Limits
  are 30, 40 and 50 mph.

The grid is the same for every map. The seatown, village and roadtown are
planned on it and then **laid on ground that wanders**, so their streets bend:
the village winds, the seatown curves, and the roadtown's dual carriageways
sweep. A junction is rigid and so is everything within its arms; a lane keeps
its width round a bend.

## Hills

Every map but the city stands on hills. They are long and low on purpose: the
autopilot ranges things from how far down the picture they sit, so a road that
curves up or down between it and the thing it is judging is what throws it. The
car is still driven on the plane; the slope reaches it as a pull along its
length, and the brakes hold against it.

## Seasons

A map is driven in one season and keeps it. The season dresses the scene and, in
winter, takes grip away; traffic drives to it. The autopilot is told nothing,
because it could not see it. Whatever falls from the sky is worked out from its
number and the clock, never stored. A [custom map](Custom-maps) can pick any
season.

## Parked cars and bays

Streets have **parking bays** marked on the pavement, never in the carriageway,
holding up to three cars each. About two bays in five along a road, and about
seven spaces in ten taken. Parked cars are solid: nothing drives them, and
nothing drives through them. They are the one piece of dressing that lives in
the simulation, so they collide.

## The city grows

Everything about a place is a function of where it is, so the town behind you is
still the town you left, and two players in a [network game](Chasing) agree on
the streets without sending any of them. See [Driving](Driving).
