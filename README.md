# Forests & Woodland Trails Elevation & Effort Estimator · ARA 3638

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estimates effort for forest trails with a Naismith-style model: time, climb per km, effort score and energy.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Estimates effort for forest trails with a Naismith-style model: time, climb per km, effort score and energy. The demo is offline and deterministic: same input, same output, every time.

- Naismith's rule: 1 hour per 5 km plus 1 hour per 600 m of ascent, before terrain.
- Climb per km separates a stroll from a mountain day faster than distance does.
- Energy here is a planning estimate, not a medical measure; eat and drink by feel and schedule.
- Load counts: every extra kilo is carried up every meter of ascent.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:36380> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Distance (km, your number)** = `14.0`
- **Total ascent (m)** = `420.0`
- **Total descent (m)** = `336`
- **Pack / load (kg)** = `8.0`

Outputs:

- **Naismith-style time (hours)**: `3.69`
- **Climb per km (m/km)**: `30.0`
- **Effort score**: `23.0`
- **Energy estimate (kcal)**: `1348.2`

```console
$ ./bin/ara3638 demo
Forests & Woodland Trails Elevation & Effort Estimator
{"agent": "ara3638", "name": "Forests & Woodland Trails Elevation & Effort Estimator", "inputs": [14.0, 420.0, 336, 8.0], "result": [3.69, 30.0, 23.0, 1348.2]}
$ ./bin/ara3638 calculate 14.0 420.0 336 8.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3638","port":36380}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not navigation: this agent has no external map, no GPS and no live data - every distance, scale, offset and declination is a number you type from your own map or plan. Route, bearing and effort math is exact for the stated model (flat local offsets, Naismith-style effort), but real terrain, weather, closures and your condition decide the day. Always carry a real map and compass and check official sources before going.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
