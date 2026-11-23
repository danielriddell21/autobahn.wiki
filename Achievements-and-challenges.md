# Achievements and challenges

## Achievements

The Career page (title screen, Career) lists what you have done at the wheel as a
grid of tiles under an "Achievements n of N" heading, each tile saying how it is
earned and ticked once it is. Nothing pays; an achievement may unlock a secret paint, and
that is all. Only a drive you took the whole way counts, as with bounty: one the
autopilot had a hand in, a chase, co-op, a [custom map](Custom-maps) or a
challenge earns nothing and is not counted.

| Group | Achievements |
|---|---|
| driving | drive a mile; drive 26 miles; drive 500 km in all; drive 2 km, then 10 km, without a fault; stop at 25 red lights in a row |
| police and bounty | escape a pursuit; escape ten; get through a roadblock; reach wanted level three; bank 1,000 bounty; bank 10,000 |
| collection | drive in every season; in every kind of weather; every car; on a map from every pack |

Three more are hidden until earned: reaching wanted level five, getting through
ten roadblocks, and driving every place. That last one unlocks **british racing
green**, the paint the shop never sells.

## Challenges

The Challenges row lists eight fixed runs, two on every map: a sprint and a
no-fault run, which in the village is in the rain and in the roadtown under dense
roadworks. Each is a seed on
a map under fixed rules (sixty seconds, 70 traffic, 7 police), scored against the
**autopilot's own score on the same seed**, its ghost.

| Goal | Score |
|---|---|
| sprint | the distance driven, less 25 m for every penalty point |
| no faults | the distance driven before the first fault, or the time runs out |

Medals are shares of the ghost's score: **bronze** at half of it, **silver** at
80% and **gold** at beating it. A challenge row shows the ghost and your best.
`F5` retries the run.

The ghost is a number only, worked out ahead of time by `tools/eval` and checked
in as `ghosts.json`; a test proves the numbers still reproduce. Only a human can
pass: a run the autopilot helped with is scored as forfeit, so it sets the score
and never collects the medal. A challenge is a score and not a drive, so it
banks no bounty or earnings and counts for no achievements. The challenge is
driven in a car of your own choosing, but the place and the rules are fixed.

One goal is not done yet, "escape at three stars"; see
[Known limitations](Known-limitations).
