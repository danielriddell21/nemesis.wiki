# nemesis

> *n.* the pursuer you cannot shake. This one remembers.

A procedurally generated first-person stealth game written in Go with [Ebiten](https://ebitengine.org/) v2, hunted by an Alien-Isolation-style AI.

Every run drops you into a freshly generated station — rooms and corridors threaded with crawl-height vent ducts — with one other thing aboard. Bring the generator consoles online, then reach the airlock, without being caught by a hunter that hears your footsteps, sees you in the light, stalks you through the vents, and is quietly steered toward you by a director that always knows where you are but never tells it exactly. Clear a station and you descend to the next, deeper deck — against the same hunter, which **remembers what you did**. Levels are deterministic from a seed.

![nemesis gameplay](https://raw.githubusercontent.com/danielriddell21/nemesis/trunk/docs/demos/corridors.gif)

## Documentation

| Page | Description |
|---|---|
| [Features](Features) | Stations, the hunter, learning, tools and the descent |
| [Controls](Controls) | Keyboard and mouse bindings |
| [CLI](CLI) | Flags and the AI visualiser |
| [How the hunter thinks](How-the-hunter-thinks) | Senses, state machine and the director |
| [Architecture](Architecture) | The layered, headless-testable design |
| [Demos](Demos) | How to read the visualiser, and the captures in motion |

## Install

### Homebrew (macOS)

```bash
brew install --cask danielriddell21/tap/nemesis
```

### From source

On Linux and Windows, build from source:

```bash
go build ./cmd/nemesis
```

<details>
<summary>Linux: OpenGL/X11 libraries</summary>

The window needs OpenGL/X11. On Debian/Ubuntu:

```bash
sudo apt install libgl1-mesa-dev libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev
```
</details>

## Links

- [GitHub](https://github.com/danielriddell21/nemesis)
- [License](https://github.com/danielriddell21/nemesis/blob/trunk/LICENSE)
