<p align="center">
  <a href="https://github.com/moi-meta/moi"><img src="https://raw.githubusercontent.com/moi-meta/.github/main/profile/horizon.svg" width="100%" alt="moi — the mint pixel robot at sunrise over a mountain lake"></a>
</p>

<h3 align="center">Build native apps with Chez Scheme and SDL3</h3>

<p align="center">
  Write reactive views and event handlers in <strong>moi</strong>. Edit the app while it runs, then compile it for distribution.<br>
  Windows and Android · Desktop previews for Linux and macOS
</p>

<p align="center">
  <a href="https://github.com/moi-meta/moi#installation"><strong>Get started</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/moi-meta/moi/tree/main/docs">Guides</a> &nbsp; · &nbsp;
  <a href="https://github.com/moi-meta/moi/tree/main/examples">Examples</a> &nbsp; · &nbsp;
  <a href="https://github.com/moi-meta/moi">Source</a> &nbsp; · &nbsp;
  <a href="https://moi-meta.github.io/moi-registry/">Packages</a>
</p>

## Made with moi

<p align="center">
  <a href="https://github.com/moi-meta/moi/tree/main/examples/daybreak"><img width="28%" src="https://raw.githubusercontent.com/moi-meta/moi/6d27ad5f802f24417720156534b18e1a553d5d98/docs/daybreak.png" alt="Daybreak showing today's tasks beneath a sunrise and a hot air balloon"></a>&nbsp;&nbsp;<a href="https://github.com/moi-meta/moi/tree/main/examples/sona"><img width="68%" src="https://raw.githubusercontent.com/moi-meta/moi/6d27ad5f802f24417720156534b18e1a553d5d98/docs/sona-windows.png" alt="Sona playing Afterglow with a vinyl record and a music library beside the player"></a>
</p>

- **[Daybreak](https://github.com/moi-meta/moi/tree/main/examples/daybreak)** · Plan your day, check off a task and watch the landscape fade from sunrise to starlight.
- **[Sona](https://github.com/moi-meta/moi/tree/main/examples/sona)** · Browse a local music library, build a queue or settle in for a movie with subtitles.
- **[Folio](https://github.com/moi-meta/moi/tree/main/examples/folio)** · Write offline and switch between English and Persian to see the layout mirror itself.
- **[Relay](https://github.com/moi-meta/moi/tree/main/examples/relay)** · Watch two workers send messages into a single UI event loop.

## Behind the bounce

Tap the robot in the [demo](https://github.com/moi-meta/moi/releases/latest) and it hops. The [tap handler](https://github.com/moi-meta/moi/blob/main/examples/demo/model.moi) sets `raised?` for 220 milliseconds. Drag the robot instead and it follows your finger.

```scheme
(def lift
  (cond
    [drag
     (max -12
       (min 32 (- (cdr drag))))]
    [state.raised? 22]
    [else 0]))
```

Try changing `22` to `32` in [the mascot view](https://github.com/moi-meta/moi/blob/main/examples/hello.moi#L163-L173) during a [live session](https://github.com/moi-meta/moi/blob/main/docs/development.md). On the next tap the robot jumps higher and keeps its tap count.

Test a model and its view in the same file with [moi/test and moi/test/screen](https://github.com/moi-meta/moi/blob/main/docs/testing.md#testing-an-app), included in the SDK since 0.61.0.

## Packages

Run `moi search` in the SDK, then `moi info moi-sound` to see supported targets and dependencies. Install with `moi add moi-sound` from a project. Each package has its own release history and license.

| Package | What you can build |
| --- | --- |
| [moi-icons](https://github.com/moi-meta/moi-icons) | Navigation and playback controls with tintable SVG icons |
| [moi-forms](https://github.com/moi-meta/moi-forms) | Forms with change tracking and validation for each field |
| [moi-i18n](https://github.com/moi-meta/moi-i18n) | Multilingual interfaces with plural rules and right-to-left layouts |
| [moi-channels](https://github.com/moi-meta/moi-channels) | Cancellable workers, channels, pipelines and topic subscriptions |
| [moi-sound](https://github.com/moi-meta/moi-sound) | Short sound effects with pitch, panning, groups and fades |
| [moi-metadata](https://github.com/moi-meta/moi-metadata) | A library index with track tags and embedded album covers |
| [moi-playback](https://github.com/moi-meta/moi-playback) | Audio and video controls using the OS player or a decoder plugin |
| [moi-mpv](https://github.com/moi-meta/moi-mpv) | Music and video players with audio and subtitle selection |
| [moi-spectrum](https://github.com/moi-meta/moi-spectrum) | Color tools that convert hue, saturation and value to RGB |
| [moi-swatches](https://github.com/moi-meta/moi-swatches) | Interactive palettes with keyboard focus and accessible color labels |
| [moi-charts](https://github.com/moi-meta/moi-charts) | Animated bars, lines and sparklines · Preview |
| [moi-markdown](https://github.com/moi-meta/moi-markdown) | Markdown previews with headings, lists and code blocks · Preview |

**[Explore the catalog](https://moi-meta.github.io/moi-registry/)** · [Publish a package](https://github.com/moi-meta/moi/blob/main/docs/plugins.md) · [See the roadmap](https://github.com/moi-meta/moi/blob/main/PLAN.md)
