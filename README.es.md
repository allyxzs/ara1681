# ARA 1681 · Laboratorio de Luz y Color

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Mezcla canales RGB, calcula la luminancia percibida y la contribución de cada canal, y muestra el color resultante en vivo.

## Qué hace

Luminancia = 0,2126·R + 0,7152·G + 0,0722·B (pesos Rec. 709).

- Canal rojo (0–255): `240`
- Canal verde (0–255): `180`
- Canal azul (0–255): `60`

Entradas de la demo `[240, 180, 60]` → **Luminancia relativa = 184.092 0–255**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Cómo ejecutarlo

```sh
make serve   # http://127.0.0.1:16810
./bin/ara1681 demo
./bin/ara1681 calc exemplo/entrada.json
./bin/ara1681 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1681","porta":16810}` · `GET /api/demo` · `POST /api/calc` con `{"x":…,"y":…,"z":…}`.

## Pruebas

```sh
make check   # pruebas + demo + diff del gráfico + ejemplo
```
Las pruebas cubren la fórmula central, la página trilingüe (diccionarios EN/PT/ES con claves idénticas, selector, preferencia guardada) y los tres README.

## Privacidad

Local y privado: escucha solo en `127.0.0.1:16810`, solo biblioteca estándar, cero dependencias, sin CDN, sin telemetría, sin cuenta. La demo es determinista y offline (fecha de referencia fija 2026-12-18, entradas ficticias).

## Límites honestos

Local y privado: tus datos nunca salen de esta máquina. Modelo educativo simplificado — las entradas no se validan contra instrumentos reales y los resultados llevan la incertidumbre de los factores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
