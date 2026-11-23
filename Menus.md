# Menus

The game opens on a title page, set in one look (a dark ground, white type and a
single blue for what is selected). Green means yours or done, amber means for
sale, next or a warning, and grey means locked. A map, car, pack or paint you do
not hold is shown greyed, with how far there is to go, and is never allowed to
start.

The keys are the same everywhere: the arrow keys (or `W` `A` `S` `D`) move and
change, `Enter` selects and `Esc` goes back one page. The bar along the bottom says
what each key does on the page you are on.

The mouse does the same. Moving over something selects it, a left click is `Enter`
(on a bar, the half you click moves it left or right, and on a card or a pill it
picks that one), the wheel is up and down, and a right click goes back. The menus
also make small sounds: a tick as the selection moves, a chime when something is
chosen, a falling note going back and a dull one when a locked row refuses you.

```
Title ─┬─ Play ─┬─ Free drive ── Custom map
       │        ├─ Challenge
       │        └─ Multiplayer ── Lobby
       ├─ Garage
       ├─ Career
       ├─ Settings
       └─ Quit ── dialog
Drive ── Esc ── Pause ─┬─ Garage
                       ├─ Settings
                       └─ (multiplayer: Esc ── Leave dialog)
```

## Behind the menus

The autopilot drives the map you have chosen behind every page except the garage
and pause. It is a real drive with no HUD, no police and light traffic, and it
banks nothing: it never counts toward bounty, earnings or achievements.
Settings, Menus turns it off, and the pages then stand on a plain backdrop. A run
told what to do on the command line (`-host`, `-join`, `-chase`, `-frames` and the
like) has no menus at all.

## Title

Play, Garage, Career, Settings and Quit, each saying what it is set to beside it
(the mode and map last chosen, the car and paint, NEW when a pack has just
unlocked). A card on the right follows the selection. `Esc` asks before quitting.

## Play

Everything that starts a drive, behind a three-way switch.

- **Free drive** has five map cards (city, seatown, village, roadtown and a
  [custom map](Custom-maps)), each with its season. Under them are who drives,
  the autopilot's [style](The-autopilot#driving-modes), the
  [weather](Weather-and-roadworks), the time of day and the car. The button is
  **Drive**, or **Watch the autopilot**.
- **Challenge** has a card for each [challenge](Achievements-and-challenges) with
  its goal, the autopilot ghost's score and your best. It banks nothing, and `F5`
  retries it on the road.
- **Multiplayer** has **Host a game** (a [chase](Chasing) or [co-op](Co-op), a map
  and a car) and **Join a game** (the host's address; port 7777 is assumed).

The page opens where you left it.

## Lobby

A card over the menu drive that waits for the other player. A host sees the address
to give out: the machine's LAN address and the port, with Copy, and the listen
address only if no LAN address can be found. A joiner sees the host being reached.
Both see two player slots with the car and paint, and Cancel. If hosting or
joining fails, the game returns to the title with the reason.

## Garage

Its own place, with the [shop](Packs-and-garage) folded in. The car is on a
turntable with a tag (DRIVING, YOURS, FOR SALE or LOCKED) and four bars for top
speed, acceleration, grip and weight, with a tick where the car you drive now
stands. Paints are a grid of swatches, and every player car is in a line along
the bottom with a filter for everything, yours or for sale. A car or paint you do
not own shows its price, greyed when your earnings fall short, and a locked car
says which pack opens it. In a chase the car's shape is fixed and the garage says
so.

## Pause

`Esc` on the road. It shows the map and season, the mode and whether the drive is
banking, and six tiles for time, distance, bounty so far (or the ghost's score in a
challenge), wanted level, faults and top speed. Resume, Restart, the autopilot
switch (free drive only), Garage and All settings are on the left, with Abandon the
drive apart in red, and quick settings for viewpoint, AI camera, box labels and
volume are on the right.

In a network game `Esc` opens a leave dialog instead, and the game keeps running
behind it, so the other player never freezes.

## Career

Three tiles for bounty banked, earnings and the next pack. The packs run down the
left in price order, each with its maps, its cars and how much bounty is left. The
achievements are a grid on the right under an "Achievements n of N" heading; each
tile says how it is earned, earned ones carry a green tick, and a hidden one shows
`???` until it is earned.

## Settings

In sections: Menus (the menu drive), Sound (volume, sound, menu sounds), Display
(full screen, window size, VSync), View, World (traffic, police, day length) and
Autopilot (jobs on auto). The display settings apply as you change them. Each row says what it does. Weather, start
time and autopilot style are chosen for a drive on Play. Settings are saved when
the page closes.

## Custom map

Sliders on the left in sections (Start, Layout, Land, Rules, Share) and a plan of
the map on the right, drawn by the generator from the settings so it shows what
you will drive. A value past the measured range turns amber and the map is tagged
unsupported. See [Custom maps](Custom-maps).

## Window size

The pages are laid out for a window of at least 1280 by 720, so a run through the
menus is never opened smaller than that. `-width` and `-height` can only make it
larger, and they win over the size chosen in Settings, Display.

## Type

The menus are set in Overpass (regular, bold and extra bold), under the SIL Open
Font License, embedded in the program. It is the one thing the game does not
generate. The in-drive HUD keeps raylib's own face.
