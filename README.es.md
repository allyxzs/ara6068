# Cronista de Escuelas y Cursos del Barrio · ARA 6068

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6068/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6068/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Escuelas y Cursos del Barrio logo">

**Diario de actividades y reuniones de la escuela.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Diario de actividades y reuniones de la escuela. La demo es offline y determinística: misma entrada, misma salida, siempre.

- Decisiones de reunión, fechas de feria, quién se ofreció para qué: un registro breve tras cada actividad escolar mantiene ordenada la historia del período.
- Registra tus notas y decisiones acordadas; los datos personales de otros niños y familias no pertenecen al diario.
- El progreso es información, no presión: una semana de ciudad más lenta es un dato para el plan, y la vida real marca el ritmo antes que cualquier plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus vecinos, tu casa o ti se envía a ningún lugar.

![Captura de pantalla](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60680> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Actividades y reuniones de la escuela por registrar** = `96.0`
- **Registros ya escritos** = `30.0`
- **Registros escritos por semana** = `4.0`
- **Semanas del período lectivo** = `12.0`

Salidas:

- **Registros que faltan escribir**: `66.0`
- **Necesario por semana**: `5.5`
- **Proyección de registros**: `78.0`
- **Progreso del diario (%)**: `31.25`

```console
$ ./bin/ara6068 demo
Neighborhood Schools & Courses Chronicler
{"agent": "ara6068", "name": "Neighborhood Schools & Courses Chronicler", "inputs": [96.0, 30.0, 4.0, 12.0], "result": [66.0, 5.5, 78.0, 31.25]}
$ ./bin/ara6068 calculate 96.0 30.0 4.0 12.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6068","port":60680}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. Confirma horarios, reglas de matrícula y detalles de transporte con la propia escuela. Registra tus notas y decisiones acordadas; los datos personales de otros niños y familias no pertenecen al diario.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (60xx · Barrio, Ciudad y Vida Urbana).
