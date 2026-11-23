# autobahn

> *autobahn* — a quarter mile at a time. The autopilot manages fifteen miles an hour, and never gets a ticket.

A 3D driving game in Go. Part one is you, a car, and procedurally generated British places — a city, a seatown, a village and a roadtown, each in its own season — with traffic, lights, signs, road rules, weather, roadworks and police. Part two hands the same car to an autopilot that sees the world **only through a camera**, as colour-coded detection boxes it has to read back out of the pixels.

Both drivers are scored by the same judge, so the comparison is honest. As of v1.8 there are also jobs to take for pay, packs to unlock, a garage and shop, achievements, challenges against the autopilot's own score, custom maps, and co-op.

![The autopilot driving the city](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/drive.gif)

*The autopilot at the wheel. The panel in the corner is the image it is reading.*

## Documentation

| Page | Description |
|---|---|
| [Controls](Controls) | Keyboard bindings and command-line flags |
| [Menus](Menus) | The title page, Play, Garage, Career, Settings and the drive behind them |
| [Driving](Driving) | The endless city, the rules, the traffic and the police |
| [Maps and seasons](Maps-and-seasons) | The four maps, their seasons, hills, curved roads and parked cars |
| [Weather and roadworks](Weather-and-roadworks) | Rain, fog and storms, and streets that are dug up |
| [The autopilot](The-autopilot) | What it sees, what it knows, and how it drives |
| [Jobs and earnings](Jobs-and-earnings) | The job menu, pay rules, and what each pack's jobs are |
| [Packs and garage](Packs-and-garage) | Packs, bounty prices, cars, paints and the shop |
| [Night events](Night-events) | Markets, fireworks, street meets and football crowds |
| [Achievements and challenges](Achievements-and-challenges) | What is counted, and scoring against the autopilot |
| [Custom maps](Custom-maps) | Sliders, share codes and the unsupported flag |
| [Chasing](Chasing) | Pursuit mode, solo and over the network via the lobby |
| [Co-op](Co-op) | Two cars on a team, or two players in one car |
| [Sound](Sound) | Everything synthesised at startup |
| [Built on crucible](Built-on-crucible) | Which shared packages it uses, and what it needed |
| [Demos](Demos) | How the media above is generated |
| [Architecture](Architecture) | Package layout and testing |
| [Known limitations](Known-limitations) | What it does not do yet |

## Install

### Homebrew (macOS)

```bash
brew install --cask danielriddell21/tap/autobahn
```

### From source

```bash
go run -tags x11 ./cmd/autobahn            # the x11 tag is Linux-only
go run -tags x11 ./cmd/autobahn -autopilot
```

Or with `just`, which picks the right tag for you:

```bash
just run              # drive it yourself
just drive            # hand the car to the autopilot
just eval -map all    # score the autopilot on every map
just ci               # lint + test + build + the boundary check + the autopilot gate
```

raylib needs a windowing backend. On Linux, `-tags x11` builds against X11 alone, which avoids needing the Wayland development headers; on macOS and Windows no tag is required.

Everything is generated in code — geometry, layout, materials. There are no asset files, nothing is downloaded at runtime, and the whole thing runs offline.

## Links

- [GitHub](https://github.com/danielriddell21/autobahn)
- [License](https://github.com/danielriddell21/autobahn/blob/trunk/LICENSE)
