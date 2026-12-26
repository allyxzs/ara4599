# Tabletop Atlas · ARA 4599

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4599/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4599/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Tabletop Atlas logo">

**Hub ara4599 Tabletop Atlas: trilingual catalog of the 99 agents of the 45xx family with search and filters by theme and role.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Hub ara4599 Tabletop Atlas: trilingual catalog of the 99 agents of the 45xx family with search and filters by theme and role. The demo is offline and deterministic: same input, same output, every time.

- Search by number, name, theme or role in any of the three languages; filters combine with the text search.
- 20 themes x 5 roles (Planner, Organizer, Chronicler, Guide, Curator), 99 agents ara4500-ara4598 plus this hub.
- Progress is information, not pressure: a slower week is data for the plan, and the table is for people first.
- Everything stays on this device: export a local JSON backup you control; nothing about your games or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:45990> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Agents in the catalog** = `99.0`
- **Agents catalogued** = `99.0`
- **Agents reviewed per pass** = `20.0`
- **Review passes planned** = `5.0`

Outputs:

- **Agents still to catalogue**: `0.0`
- **Needed per pass**: `0.0`
- **Projected catalogued**: `99.0`
- **Catalogued share (%)**: `100.0`

```console
$ ./bin/ara4599 demo
Tabletop Atlas
{"agent": "ara4599", "name": "Tabletop Atlas", "inputs": [99.0, 99.0, 20.0, 5.0], "result": [0.0, 0.0, 99.0, 100.0]}
$ ./bin/ara4599 calculate 99.0 99.0 20.0 5.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4599","port":45990}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your game data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no betting and no real money, no accounts and no tracking. Dice and luck content teaches probability only and never recommends a wager. 20 themes x 5 roles (Planner, Organizer, Chronicler, Guide, Curator), 99 agents ara4500-ara4598 plus this hub.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (45xx · Board Games, RPG & Analog Games).
