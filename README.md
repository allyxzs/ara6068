# Neighborhood Schools & Courses Chronicler · ARA 6068

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6068/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6068/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Schools & Courses Chronicler logo">

**Diary of school activities and meetings.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of school activities and meetings. The demo is offline and deterministic: same input, same output, every time.

- Meeting decisions, fair dates, who volunteered for what: a short diary after each school activity keeps the term story straight.
- Record your own notes and agreed decisions; personal data about other children and families does not belong in the diary.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60680> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **School activities and meetings to log** = `96.0`
- **Entries already written** = `30.0`
- **Entries written per week** = `4.0`
- **Weeks of the school term** = `12.0`

Outputs:

- **Entries still to write**: `66.0`
- **Needed per week**: `5.5`
- **Projected entries**: `78.0`
- **Diary progress (%)**: `31.25`

```console
$ ./bin/ara6068 demo
Neighborhood Schools & Courses Chronicler
{"agent": "ara6068", "name": "Neighborhood Schools & Courses Chronicler", "inputs": [96.0, 30.0, 4.0, 12.0], "result": [66.0, 5.5, 78.0, 31.25]}
$ ./bin/ara6068 calculate 96.0 30.0 4.0 12.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6068","port":60680}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Confirm schedules, enrollment rules and transport details with the school itself. Record your own notes and agreed decisions; personal data about other children and families does not belong in the diary.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
