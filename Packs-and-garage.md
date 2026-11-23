# Packs and garage

![Every car the garage offers](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/garage.png)

Two purses, kept apart:

- **Bounty** is what a pursuit banks once you get clear. It only ever opens
  packs. The total is a lifetime one, so you work through the packs in order by
  getting away from the police.
- **Earnings** are what [jobs](Jobs-and-earnings) pay. They only ever buy things
  in the shop.

Only a pursuit you drove all of banks bounty: one the autopilot touched, or a
chase, does not count. `-unlock-all` offers everything without either, and then
there is nothing to buy.

## Packs

Everything ships in the one binary. A map or a car no pack lists belongs to the
base game, so nothing is locked by accident, and the menus never offer what is
locked.

| Pack | Bounty to unlock | Adds |
|---|---|---|
| base | free | the city, and the hot hatch, hatchback, saloon, estate, taxi and van |
| seaside escape | 3,000 | the seatown; convertible, city car |
| village green | 9,000 | the village; 4x4, SUV |
| motorway madness | 18,000 | the roadtown; minibus, grand tourer |
| emergency services | 24,000 | ambulance, fire engine, response car; call-out jobs |
| taxi rank | 30,000 | black cab, courier van; fare and courier jobs |
| racing legends | 38,000 | race coupe, roadster, proto; racing jobs |
| night events | 48,000 | no map or car; [evening events](Night-events) |

The prices are set for a driver who keeps getting away, reaching the first packs
after roughly a quarter of an hour, three quarters, and an hour and a half. The
Career page shows how far along you are toward each.

## Cars and paints

The garage (title screen or pause menu) shows the car on a turntable with its
speed, acceleration, grip and weight, a grid of paints, and every car in a line
along the bottom. You start in the hot hatch in rosso. The `-car` and `-paint` flags take the same names,
spaces dropped. A car is drivable once its pack is held **and** it is owned.

Car prices, in earnings. The hot hatch is free.

| Car | Price | Car | Price |
|---|---|---|---|
| hatchback | 1,500 | grand tourer | 15,000 |
| van | 2,000 | black cab | 5,000 |
| saloon, estate | 2,500 | courier van | 4,500 |
| city car | 3,000 | ambulance | 12,000 |
| taxi | 3,500 | fire engine | 18,000 |
| convertible | 6,000 | response car | 10,000 |
| 4x4 | 7,000 | race coupe | 14,000 |
| minibus | 8,000 | race roadster | 20,000 |
| SUV | 9,000 | race proto | 30,000 |

The prices for the taxi, emergency and racing cars are provisional.

Paints are bought once and work on every car: **300** for racing blue, arctic
white, jet black, silver and gunmetal; **600** for sunburst yellow, plum,
tangerine, lime and teal. Rosso is free. **British racing green** is never for
sale: it is won with an achievement (see
[Achievements and challenges](Achievements-and-challenges)).

## The shop

The shop is part of the garage: a car or paint you do not own shows a Buy button
with its price, and a filter along the bottom narrows the line to what is for
sale. It offers cars whose pack is held and paints that are not secret. A locked pack's cars never
appear.
