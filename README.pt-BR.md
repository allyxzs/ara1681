# ARA 1681 · Laboratório de Luz e Cor

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Mistura canais RGB, calcula a luminância percebida e a contribuição de cada canal, e mostra a cor resultante ao vivo.

## O que faz

Luminância = 0,2126·R + 0,7152·G + 0,0722·B (pesos Rec. 709).

- Canal vermelho (0–255): `240`
- Canal verde (0–255): `180`
- Canal azul (0–255): `60`

Entradas da demo `[240, 180, 60]` → **Luminância relativa = 184.092 0–255**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Como rodar

```sh
make serve   # http://127.0.0.1:16810
./bin/ara1681 demo
./bin/ara1681 calc exemplo/entrada.json
./bin/ara1681 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1681","porta":16810}` · `GET /api/demo` · `POST /api/calc` com `{"x":…,"y":…,"z":…}`.

## Testes

```sh
make check   # testes + demo + diff do grafico + exemplo
```
Os testes cobrem a fórmula central, a página trilíngue (dicionários EN/PT/ES com chaves idênticas, seletor, preferência salva) e os três READMEs.

## Privacidade

Local e privado: escuta só em `127.0.0.1:16810`, só biblioteca padrão, zero dependências, sem CDN, sem telemetria, sem conta. A demo é determinística e offline (data de referência fixa 2026-12-18, entradas fictícias).

## Limites honestos

Local e privado: seus dados nunca saem desta máquina. Modelo educacional simplificado — as entradas não são validadas contra instrumentos reais e os resultados carregam a incerteza dos fatores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
