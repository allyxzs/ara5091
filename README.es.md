# Organizador de Pixel Art Animado · ARA 5091

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5091/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5091/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Pixel Art Animado logo">

**Organizador de pixel art animado con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de pixel art animado con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su carpeta: nombra páginas, capas y referencias una vez y la preparación deja de comerse la primera media hora en la mesa de dibujo.
- El pixel art animado se mueve en bloques: desplaza formas enteras, bloquea la paleta y previsualiza al tamaño real antes de añadir un fotograma.
- El progreso es información, no presión: una semana de dibujo más lenta es un dato para el plan, y el descanso de manos, ojos y espalda va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus páginas, escenas, referencias o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:50910> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (animaciones en pixel art)** = `32.0`
- **Ya organizados** = `8.0`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `9.0`

Salidas:

- **Falta organizar**: `24.0`
- **Necesario por semana**: `2.67`
- **Proyección de organizados**: `26.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5091 demo
Animated Pixel Art Organizer
{"agent": "ara5091", "name": "Animated Pixel Art Organizer", "inputs": [32.0, 8.0, 2.0, 9.0], "result": [24.0, 2.67, 26.0, 25.0]}
$ ./bin/ara5091 calculate 32.0 8.0 2.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5091","port":50910}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus páginas, escenas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y obras protegidas solo en fragmentos cortos con crédito, sin redistribuir. Respeta los derechos de autor: obras protegidas solo en fragmentos cortos con crédito, sin redistribuir; dibuja y publica obra tuya o licenciada para ti. El pixel art animado se mueve en bloques: desplaza formas enteras, bloquea la paleta y previsualiza al tamaño real antes de añadir un fotograma.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (50xx · Animación, Cómics e Ilustración).
