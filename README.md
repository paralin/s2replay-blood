<h1 align="center">s2replay (Blood)</h1>

<p align="center">
  <strong>Experimental first-principles Source 2 (<code>PBDEMS2</code>) replay parser and Deadlock analysis library in <a href="https://github.com/anomalyco/blood">Blood</a>.</strong><br>
  Fast, allocation-bounded streaming <code>.dem</code> decoding, entity tracking, match timelines, and clip cutting.
</p>

<p align="center">
  <a href="#getting-started">Getting started</a> ·
  <a href="https://github.com/paralin/s2replay">s2replay (Go)</a> ·
  <a href="https://github.com/anomalyco/blood">Blood</a> ·
  <a href="https://hyperline.gg">hyperline.gg</a>
</p>

<p align="center">
  <img alt="Blood v0.0.19+" src="https://img.shields.io/badge/Blood-v0.0.19+-b3261e?style=flat-square">
  <img alt="Source 2 PBDEMS2" src="https://img.shields.io/badge/Source_2-PBDEMS2-2b2b2b?style=flat-square">
  <img alt="Deadlock" src="https://img.shields.io/badge/Game-Deadlock-e4572e?style=flat-square">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green?style=flat-square">
</p>

---

> **Experimental:** This repository (`paralin/s2replay-blood`) is an active,
> experimental Blood version of [s2replay](https://github.com/paralin/s2replay) in
> the [Blood](https://github.com/anomalyco/blood) programming language
> (`v0.0.19+`). Rather than a 1:1 Go translation, it redesigns the parser and
> analysis pipeline from first principles around how Deadlock replay consumers
> actually use it—targeting lower memory, fewer per-tick allocations, and a
> clean capability-isolated package hierarchy. For the Go library today, use
> [s2replay](https://github.com/paralin/s2replay).

**s2replay-blood** decodes [Source 2] (`PBDEMS2`) replay files in pure Blood
and produces typed, attributed Deadlock event streams, fixed-step match
timelines, exact-tick runback snapshots, and cut `.dem` clips.

[Source 2]: https://developer.valvesoftware.com/wiki/Source_2
[Deadlock]: https://store.steampowered.com/app/1422450/Deadlock/

## Design goals

- **First-principles hot path**: Compiles sendtable field paths into flat slot
  indices, uses table-driven Huffman field-path decoding and reusable scratch
  buffers, and skips decoding the entity classes, messages, string tables, and
  modifier queues that the active consumer does not request. A wanted class is
  decoded whole: the mask does not select single fields.
- **Single-pass streaming**: Reads one outer `PBDEMS2` command at a time and
  feeds events directly into streaming interval analysis, match timeline
  builders, or moment/clip scanners. Events, intervals, and clips take bounded
  memory regardless of match length, and a timeline grows only with its result.
- **Wire-compatible outputs**: Emits Deadlock `MatchTimeline`, `ReplayEvent`,
  and analysis Protobuf/JSONL outputs compatible with downstream tooling while
  allowing cleaner internal Blood APIs. [Differences from the Go library](#differences-from-the-go-library)
  lists every deliberate exception.
- **Clean narrowing package hierarchy**: Pure `caps: []` wire, container,
  entity, event, and analysis packages with thin filesystem/CLI adapters built
  on [aperturerobotics/blood-cli](https://github.com/aperturerobotics/blood-cli).
- **Enforced style discipline**: Every package passes `blood check`,
  `blood lint`, `bloodstyle`, and `blood test`, backed by a hot-path audit and
  real Deadlock `.dem` benchmarks.

## Architecture

| Layer | Responsibility |
| --- | --- |
| `proto/**` | Reflect-free Blood Protobuf codecs for Source 2 demo/net/user messages, `ReplayEvent`, `Analysis`, and `MatchTimeline`. |
| `wire/` | Bit reader, Snappy block decompressor, Huffman field-path decoder, and Source 2 quantized float codecs (`caps: []`). |
| `demo/` | Streaming `PBDEMS2` container reader, string tables, sendtable compiler, flat-slot entity store, and selective class, message, and table masks (`caps: []`). `demo/names` has the schema's names, and `demo/file` is the `.Fs` adapter. |
| `events/` | Deadlock event attribution (damage, neutral camp damage, kills, abilities, purchases, modifiers, troopers, projectiles, match clock), with JSON Lines in `events/jsonl` (`caps: []`). |
| `analysis/` | Streaming interval analyzer, fixed-step `MatchTimeline` builder (`timeline`), exact-tick runback facts (`runback`), and world census and segment/teamfight evidence (`evidence`) (`caps: []`). |
| `clip/` | `PBDEMS2` tick-range cutter, demo joiner, fingerprint, and camera-stripper (`caps: []` core + thin `.Fs` adapter in `clip/file`). |
| `json/`, `digest/` | JSON writer, and a SHA-256 that names demo files. Nobody has reviewed the digest for security, so use it for no secret and no signature (`caps: []`). |
| `cmd/**` | Command-line tools (`s2replay`, `democlip`, `demolayout`, `demomoments`, `runback-facts`) on `blood-cli`. |

## Getting started

Install [Blood](https://github.com/anomalyco/blood) (`v0.0.19+`) and ensure
`blood` is on your `PATH`, then run the workspace checks from the repository
root:

```sh
# Type-check all workspace packages
blood check

# Run Blood's built-in linter
blood lint

# Run all unit and replay parity tests
blood test

# Build the s2replay CLI binary
blood build cmd/s2replay
```

### Inspect and analyze a replay

```sh
# Print file header, tick span, and command counts
s2replay parse match.dem

# Stream attributed events as JSON Lines or length-delimited protobufs
s2replay emit --format jsonl match.dem
s2replay emit --format pb match.dem > events.pb

# Stream inventory intervals, modifier intervals, and optional combat windows
s2replay analyze --format jsonl --combat-gap 8 --combat-events damage,modifier match.dem

# Write the whole match as one MatchTimeline message, with a track of each hero
s2replay timeline --track-step 0.1 match.dem > timeline.pb

# Print the world at one tick, or at a time on the match clock
runback-facts --demo match.dem --tick 63280
runback-facts --demo match.dem --clock 600
```

### Cut and inspect demos

```sh
# Join two ranges of ticks into one demo that the game plays from its start
democlip -o clip.dem --strip-camera match.dem:60000-60500 match.dem:120000-

# Compare the send tables and classes of demos. Only equal ones can be joined
democlip --fingerprint a.dem b.dem

# List the commands of a demo, and the messages in a range of ticks
demolayout match.dem 100-120

# Find chat, kills, streaks, shots, parries and game states worth a clip
demomoments match.dem
```

## Differences from the Go library

- **Position samples**: The Go library also reads message 145, a particle
  message, as the position of a hero. This library does not, so it leaves out
  the few false samples that result.
- **Kill streaks**: A streak of a pawn that no player is known for has the
  player slot -1.
- **Numbers**: A value that is not finite becomes zero outside entity samples,
  because JSON has no form for it.
- **Runback facts**: Open modifiers stand in the order of their start tick and
  then their subclass.
- **Clips**: `democlip` refuses a range without commands, and it writes the
  output file only when the whole clip succeeds.
- **Moments**: `demomoments` measures the distance of a parry at its own tick,
  and it reports every game state even when the game replaces the entity that
  holds it.
- **Flags**: Long flags take two dashes.

## License

MIT. See [LICENSE](LICENSE).
