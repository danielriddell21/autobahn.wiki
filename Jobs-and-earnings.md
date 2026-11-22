# Jobs and earnings

Press `J` while driving to open the job menu. A number picks a line; `J` or
`Esc` shuts it. One job runs at a time, and while one is under way the menu offers
only to cancel it. A job has a goal, a clock and a reward, and it pays
**earnings**, which the [shop](Packs-and-garage) spends. Jobs never touch the
wanted level, and bounty stays the police's.

The menu lists the base job and the jobs of every pack you hold.

## How a job ends

It fails if the clock runs out, if the police stop you, if the wanted level goes
above what the job tolerates (most tolerate none), or if it takes too many
penalty points. Each penalty point you take comes off the pay, never below zero.

**Assisted or autopilot driving pays nothing.** Turning the autopilot on cancels
the job, unless you started with `-autopilot-jobs`, which lets it go on unpaid.
The same goes for `-reckless` and for chases. A custom map or a challenge pays
nothing either. Jobs are not offered in [co-op](Co-op), and `J` does nothing
there.

## Drop-off (base game)

Drive to a point 400 to 900 m away by road and stop within six metres of it. The
clock allows for sixty per cent of the limit plus twenty seconds. It pays 100
plus two for every second the clock allowed, less 10 per penalty point.

## Taxi rank

- **Taxi fare**: stop at a pick-up, then stop at a drop-off 350 to 900 m on. The
  pay is a base of 80 plus the clock, and a tip of half the base that each
  penalty point eats into at 10. Declining a fare before boarding is not a
  failure.
- **Rush fare**: offered on about three fares in ten, at some places and times.
  Pay is 60% more, the clock allows nearly the whole limit, a first level of
  pursuit is survived, and points cost 5 each.
- **Courier run**: collect a fragile load, then stop at two to four drops. Hard
  braking, jerk and collisions damage the load, and the damage counts as penalty
  points at 12 each. A destroyed load fails the job.

Each faultless job in a row adds 10% to the next one's pay, up to five.

## Emergency services

- **Ambulance call**: collect a patient 300 to 700 m away and take them to the
  nearest hospital.
- **Fire call**: reach a fire site and hold still there for twenty seconds.
- **Response call**: attend a call at a station and hold for four seconds.

They pay a base of 200, 250 and 120 plus two a second of the clock, with the same
streak bonus, and points cost 10 each. No pursuit is tolerated. Hospitals,
stations and fire sites are found on the plan, one to a super-cell of streets,
and have a sign at the kerb.

Two blue-light ambulances also go about ordinary drives, whether or not you own
the pack: in single-player and autopilot drives and on custom maps, but not in
challenges or networked games. Traffic and the player pull over for one with its
lights on, and blocking one for more than three seconds is a fault. The autopilot
moves kerbside and eases off when it sees one closing in behind.

## Racing legends

A race runs on the streets as they are, with traffic still on the road, through
checkpoint gates, lines across the street that exist in the simulation only
and are never boxed for the autopilot.
Pay is by the length of the race and the medal or place:

| Job | What | Pay per second of par (best, middle, lowest) |
|---|---|---|
| Time trial | round a loop against the clock; gold, silver, bronze | 5, 3, 2 |
| Circuit race | three laps of a loop against three rivals; tolerates wanted level 1 | 8, 5, 3 |
| Street race | A to B against three rivals; tolerates wanted level 2 | 7, 4, 2 |
| Drift event | score slide angle times speed in a zone for a minute; bronze, silver, gold | by the score target |

A time trial's gold time is par, silver is 115% of it and bronze 135%. Last place
pays nothing. In a drift event the bronze target is somewhere between 1,500 and
3,500, silver is half as much again and gold double; the pay is that target
divided by ten, times one, two or three.

Rivals are **computed finish times**, not cars on the road: you are placed by
where your time falls among theirs.
