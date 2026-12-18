# ARA 1681 · Light and Color Lab

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Mixes RGB channels, computes perceived luminance and channel contributions, and shows the resulting color live.

## What it does

Luminance = 0.2126·R + 0.7152·G + 0.0722·B (Rec. 709 weights).

- Red channel (0–255): `240`
- Green channel (0–255): `180`
- Blue channel (0–255): `60`

Demo inputs `[240, 180, 60]` → **Relative luminance = 184.092 0–255**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Run it

```sh
make serve   # http://127.0.0.1:16810
./bin/ara1681 demo
./bin/ara1681 calc exemplo/entrada.json
./bin/ara1681 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1681","porta":16810}` · `GET /api/demo` · `POST /api/calc` with `{"x":…,"y":…,"z":…}`.

## Tests

```sh
make check   # tests + demo + grafico diff + example
```
Tests cover the core formula, the trilingual page (EN/PT/ES dictionaries with identical keys, selector, saved preference) and the three READMEs.

## Privacy

Local-first and private: binds only to `127.0.0.1:16810`, standard library only, zero dependencies, no CDN, no telemetry, no account. The demo is deterministic and offline (fixed reference date 2026-12-18, fictional inputs).

## Honest limits

Local and private: your data never leaves this machine. Simplified educational model — inputs are not validated against real instruments and results carry the uncertainty of the stated factors.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
