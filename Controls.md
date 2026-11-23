# Controls

| Key | |
|---|---|
| `W` / `S` | throttle, brake (and reverse once stopped); the arrow keys work too |
| `A` `D` | steer |
| `Space` | handbrake — it will break traction and slide |
| `Shift` | nitrous, which a slide earns back |
| `Q` / `E` | indicate left / right (press again to cancel) |
| `Tab` | **hand the car to the autopilot, and take it back** |
| `M` | cycle the autopilot's [driving mode](The-autopilot#driving-modes) |
| `C` | chase / bonnet / overhead camera |
| `V` | show or hide the AI camera panel |
| `L` | class labels on the detection boxes |
| `T` | skip ahead to the next time of day |
| `J` | open the [job menu](Jobs-and-earnings); `1`–`9` pick a line, `J` or `Esc` shuts it |
| `N` | drop back onto the nearest lane |
| `R` | return to the start |
| `F5` | retry the current [challenge](Achievements-and-challenges) |
| `Esc` | pause menu (in a [network game](Chasing) it asks before leaving the game, which keeps running behind the question) |
| `H` | help |

In [menus](Menus) the arrow keys or `W` `A` `S` `D` move and adjust, `Enter` or
`Space` selects and `Esc` goes back.

A few of these are refused in some games. `Tab` does nothing in a
[shared car](Co-op), `J` is ignored in any co-op game, and the player who
joined a network game cannot skip the time of day, because the clock is the
host's.

## Command line

| Flag | |
|---|---|
| `-map` | the place to drive: `city`, `seatown`, `village` or `roadtown` — see [Maps and seasons](Maps-and-seasons) |
| `-seed` | city generation seed |
| `-custom` | drive a [custom map](Custom-maps) from its share code, instead of `-map` and `-seed` |
| `-car`, `-paint` | the player's car and paint, as the [garage](Packs-and-garage) names them, spaces dropped |
| `-unlock-all` | offer every pack, car and paint without it being earned or bought |
| `-weather` | `clear`, `rain`, `fog`, `storm` or `drift` — see [Weather and roadworks](Weather-and-roadworks) |
| `-time` | start at `dawn`, `day`, `dusk` or `night` |
| `-daylength` | real minutes a whole day lasts; `0` holds the time of day |
| `-traffic`, `-police` | how many ambient cars and patrolling units; `-police 0` removes them |
| `-camera` | `chase`, `bonnet` or `high` |
| `-autopilot` | start with the AI driving |
| `-mode` | autopilot style: `cautious`, `normal`, `brisk`, `aggressive` or `getaway` |
| `-autopilot-jobs` | let a job go on, unpaid, while the autopilot drives |
| `-reckless` | drive the route at full throttle ignoring every rule, to exercise the police |
| `-chase` | drive a police car and chase the autopilot |
| `-host`, `-join` | host or join a network game; `-play chase`, `coop` or `coop-car` says what a hosted game is |
| `-panel` | show the AI camera panel while the autopilot drives (default on) |
| `-width`, `-height` | window size; a run through the [menus](Menus) is never opened smaller than 1280 by 720 |
| `-camwidth`, `-camheight`, `-perception` | the AI camera's size and how often it is read |
| `-frames`, `-screenshot`, `-stats`, `-debugvision` | headless runs and diagnostics |
| `-record` | capture the drive to a GIF |
| `-mute` | turn the sound off |
| `-version` | print the version and exit |

Your settings are stored between runs; a flag given on the command line always
outranks the stored value.
