# Driving

The city is a seeded grid with varied block spans, arterials every third line,
and buildings that grow taller toward the middle. Reroll it with `-seed`. It is
one of four places to drive; the other three bend and climb, and are on
[Maps and seasons](Maps-and-seasons).

## The city has no edge

It is built outward as you drive into it, a junction at a time, through
*reached → settled → wired*, and nothing is revised once built.

Every decision about a place is a function of **where that place is** rather
than of a running random stream — so the town behind you is still the town you
left, and there is always more road ahead. That is also what lets two machines
in a [chase](Chasing) agree on the streets without sending any of them: both
ends derive the same city from the same seed and coordinates.

The street plan itself comes from crucible's seeded grid lattice — see
[Built on crucible](Built-on-crucible).

The car is a bicycle model with slip angles, so it has weight transfer, it
understeers when you ask too much of the front, and the handbrake kills rear
grip and rotates it. Traffic runs the Intelligent Driver Model along the lane
graph: it queues, follows, indicates, gives way, and stops at red lights.

It is British, so:

- traffic keeps **left**, and it is the **right** turn that crosses oncoming traffic
- limits are posted in **mph** — 20 on residential streets, 30 built-up, 40 on the main roads, and 50 on the roadtown's dual carriageways
- signals run **red → red and amber → green → amber**, and red-and-amber is *not* permission to go
- **roundabouts**, circulating clockwise, giving way to the right on entry
- **give way** is the common priority marking, with stop signs the rarer case
- centre lines are **white**; the yellow paint is double yellows against the kerb
- zebra crossings, pavements and kerbs, because you will end up on one
- parked cars in marked bays on the pavement, which are solid
- roads that are dug up and signed for diversions: see [Weather and roadworks](Weather-and-roadworks)

### Roundabouts

About a quarter of the junctions are roundabouts. Traffic gives way to whatever
is already circulating and about to reach the entry — the car coming from your
right — and how small a gap a driver will accept comes from their style, so an
aggressive one pulls out into a gap a cautious one would let go.

The ring is built from short straight lanes joined end to end rather than as a
curve. That was a deliberate choice: every system that already understands a
lane — the traffic agents, the navigation route, the judge, the annotator — then
works on a roundabout with no changes whatsoever, and keeping the pieces under
five metres makes the polygon read as a circle.

### What is on the road

Traffic is not one car repainted. Each shape has its own dimensions and its own
way of driving, and each map has its own mix. The city's is:

| | |
|---|---|
| hatchback | 31% of traffic, and the reference |
| saloon | 22%, longer and heavier |
| estate | 13%, longer still, with the cabin carried right back |
| van | 14%, tall and boxy, slow to get going and slower to stop |
| taxi | 8%, upright, and always in black |
| hot hatch | 6%, short, light, and quick |
| bus | 3%, a red double-decker |
| lorry | 3%, a rigid box lorry |

A van needs a third more room to pull up than a hot hatch and corners like it
too, so which shape is in front of you actually matters. The other maps add
convertibles, campers, 4x4s, tractors, minibuses and gritters among others.
Police drive a marked estate. The car you are given is a hot hatch, on the
grounds that it is the one being chased; the [garage](Packs-and-garage) has
more.

### Driving styles

Ambient traffic is not one driver copied out. Each car draws a `Style` that
supplies every parameter the car-following model uses, so the queue in front of
you is made of individuals:

| Style | Drives like |
|---|---|
| cautious | 18% of traffic. Under the limit, big gaps, lifts early for an amber. |
| normal | 46%. The reference the others vary from. |
| brisk | 26%. Presses on, closes up, still within the rules. |
| aggressive | 10%. Quick, close enough to fill your mirrors, and will chance an amber. |

Speed, headway, standstill gap, acceleration and braking rates, how much room
they want before pulling out of a junction, how hard they slow for a corner, and
whether they run an amber all come from the style. So do the human traits: how
readily a driver overtakes and how long they wait behind a slower car first,
whether they pass on the other side of the road or undertake, how well they keep
left, how long they take to react, how closely they watch the road, how
courteous they are to a car waiting to pull out, and how quickly they lose their
temper, close up and lean on the horn. On a road with more than one lane each
way a driver picks a lane, signals, and changes only into a gap they are happy
with. Each car then jitters its own numbers slightly, so two aggressive drivers
are not identical.

The player is not styled — a human drives however they like — and the autopilot
has its own controller.

### The rules it judges you on

A judge watches your car and logs what you break: running a red, failing to stop,
speeding, driving on the wrong side, leaving the carriageway, and collisions
(with severity from the impact speed). Each fault carries penalty points.

The judge does not care whether a human or the autopilot is driving.

### The police

![A pursuit](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/police.gif)

*A pursuit, seen from above. Nothing here is staged — the offences were earned.*

Marked units patrol the city like any other traffic, driving to the limit and
stopping at lights, until something happens.

The judge already publishes every infraction on a crucible telemetry bus for the
HUD, so the police subscribe to the same stream. An offence raises **heat** only
if they actually notice it: a unit has to be close enough to have seen it, or a
pursuit has to be under way already, in which case they are watching by
definition. Speeding down an empty side street is between you and your
conscience.

Heat becomes a **wanted level** from one to five, and the higher it is the more
units are committed to the chase. Units within range switch on
the blues, and from then on they route through the junction graph toward you
rather than wandering their patrol — greedily, picking whichever exit ends up
nearest, which is enough on a grid. On a call they are quicker, they close up,
and they will pass a red, slowing to do it.

Once a driver is wanted at level two, units stop only chasing and start getting
**ahead**. A block of three is parked across the carriageway on the road the
navigation route says you are about to take, angled across it rather than left
neatly in lane. The units furthest from you are pulled for it, so the block is
never built out of the cars currently on your tail, and it is lifted and set
again further on once you are past it.

A pursuit pays **bounty** while it lasts: nine points a second for each wanted
level while a unit has you in sight, more for ramming a unit and for running a
roadblock, and you keep it only by getting clear. Bounty opens
[packs](Packs-and-garage); it is not money, and it only counts for a pursuit you
drove all of.

Getting out of it, in the order the game will let you:

- **Evade.** Get out of sight of every unit — further than 170 m, or behind
  something — and stay there for seven seconds plus two and a half for each
  wanted level, and you are lost. The HUD says `EVADING` and counts down.
- **Cool off.** Stop offending and the heat fades on its own, so one mistake
  does not follow you across the city.
- **Pull over.** Stop with a unit alongside and you are `PULLED OVER`: the
  pursuit ends and the level clears.

`-police 0` removes them entirely. The judge still scores everything; there is
simply nobody to respond.

### Exercising it

Driving badly on purpose is tedious, so there is a controller that does it:

```sh
go run -tags x11 ./cmd/autobahn -reckless
```

It follows the road and ignores everything else — limits, signals, signs. It
slows for a corner only because a car wrapped around a building stops exercising
anything. Every fault it collects is judged through the ordinary path, so it is
the end-to-end test of the police: about 200 penalty points in twenty seconds,
and a wanted level of three.
