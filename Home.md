# stereocord

Forces true stereo, 48 kHz and a high Opus bitrate in Discord's Linux voice
module by patching `discord_voice.node`.

This wiki holds the long-form documentation. Installation, options, build
coverage and caveats stay in the
[README](https://github.com/DasPauluteli/stereocord#readme).

- **[The interface](The-interface)** — what `stereocord` does when you run it
  with no arguments: choosing a client or a module by path, reading what the
  module is currently doing to your audio, patching, and the housekeeping that
  restores or deletes what is on disk.
- **[How it works](How-it-works)** — how patch sites are located by symbol and
  signature, how every edit is validated before and after it is written, what
  the injected filter replacements do, how the builds that inline both filters
  are handled instead, how stereo is held against WebRTC's audio network adaptor
  mid-call, why there is no frame-size patch, what Discord's capture-side
  processing does to the signal before the encoder ever sees it, and how a
  patched module is read back at all when patching overwrites the very
  instructions that identify it.
- **[Measuring](Measuring)** — sending a known probe through a real call and
  measuring what comes back: round-trip delay, L/R correlation, effective
  bandwidth and low-end attenuation, plus the PipeWire routing that makes the
  capture possible.

## What the measurement looks like

![round trip](https://raw.githubusercontent.com/DasPauluteli/stereocord/main/docs/roundtrip.png)

A real round trip between two Discord desktop clients on separate machines,
only the sending one patched: L/R correlation 1.000 before, -0.004 after, with
the low end restored. The procedure is on [Measuring](Measuring).
