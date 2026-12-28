# 🌑 ARA 5821 · Organizador · Eclipses

[![CI](https://github.com/allyxzs/ara5821/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5821/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5821/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5821/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5821/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Eclipses** en el rol de **Organizador**. **Función:** Planificador seguro de observación de eclipse solar. Organiza registros, equipos, listas y responsabilidades.

- 🌑 Planificador seguro de observación de eclipse solar
- 🌑 Eclipses: mantén registros ordenados por grupo y fecha
- 🌑 Deja que tus ojos se adapten a la oscuridad por 20 minutos
- 🌑 Revisa antes fecha, lugar, fase de la Luna y condiciones del cielo

## Captura
![ARA 5821 screenshot](docs/screenshot.png)

## Demostración
![ARA 5821 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5821.cr` with specs in `spec/ara5821_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
