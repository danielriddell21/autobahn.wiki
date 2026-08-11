# autobahn

> *autobahn* — a quarter mile at a time. The autopilot manages eleven miles an hour.

A 3D driving game in Go. Part one is you, a car, and a procedurally generated British city with traffic, lights, signs, road rules and police. Part two hands the same car to an autopilot that sees the world **only through a camera**, as colour-coded detection boxes it has to read back out of the pixels.

Both drivers are scored by the same judge, so the comparison is honest.

![The autopilot driving the city](https://raw.githubusercontent.com/danielriddell21/autobahn/trunk/docs/media/drive.gif)

*The autopilot at the wheel. The panel in the corner is the image it is reading.*

## Documentation

| Page | Description |
|---|---|
| [Controls](Controls) | Keyboard bindings |
| [Driving](Driving) | The endless city, the rules, the traffic and the police |
| [The autopilot](The-autopilot) | What it sees, what it knows, and how it drives |
| [Chasing](Chasing) | Pursuit mode, solo and over the network via the lobby |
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
just ci               # lint + test + build + the boundary check
```

raylib needs a windowing backend. On Linux, `-tags x11` builds against X11 alone, which avoids needing the Wayland development headers; on macOS and Windows no tag is required.

Everything is generated in code — geometry, layout, materials. There are no asset files, nothing is downloaded at runtime, and the whole thing runs offline.

## Links

- [GitHub](https://github.com/danielriddell21/autobahn)
- [License](https://github.com/danielriddell21/autobahn/blob/trunk/LICENSE)
