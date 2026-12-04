# Tarea 4 — Semáforo de dos vías

Control de un cruce de dos avenidas con luces vehiculares y peatonales, ciclo de
**42 segundos**, sobre un **Siemens S7-1200** con **TIA Portal V19** y **S7-PLCSIM**.
Incluye la cadena de comunicación hasta una pantalla de visualización.

## Problema

El cruce debe cumplir:

- ciclo total de 42 s;
- avenida 1: 26 s en rojo, 10 s en verde, 6 s en amarillo;
- avenida 2: 18 s en rojo, 18 s en verde, 6 s en amarillo;
- verde peatonal fijo y luego intermitente en cada cruce;
- marcha y paro, con paro prioritario;
- nunca dos verdes vehiculares enfrentados: entre ambos debe haber rojo simultáneo.

El enunciado original plantea el ejercicio para un PLC Allen-Bradley; la implementación
se adaptó a Siemens conservando tiempos y comportamiento.

## Solución

Ocho etapas (`E0`–`E7`), un temporizador `TON` por etapa, una marca `Etapa` como fuente
de verdad y una copia `EtapaScan` al inicio del scan. El parpadeo peatonal de 1 Hz se
genera con dos `TON` de 500 ms alternados. Todo el Ladder vive en un solo bloque
`Main [OB1]` con **14 Networks**.

| Etapa | Duración | Avenida 1 | Avenida 2 | Peatonal |
|---|---|---|---|---|
| E0 | 1 s | Rojo | Rojo | — |
| E1 | 15 s | Rojo | Verde | Peatón 2: fijo |
| E2 | 3 s | Rojo | Verde | Peatón 2: intermitente |
| E3 | 6 s | Rojo | Amarillo | Peatón 2: intermitente |
| E4 | 1 s | Rojo | Rojo | — |
| E5 | 7 s | Verde | Rojo | Peatón 1: fijo |
| E6 | 3 s | Verde | Rojo | Peatón 1: intermitente |
| E7 | 6 s | Amarillo | Rojo | Peatón 1: intermitente |

## Contenido

| Ruta | Contenido |
|---|---|
| [`ESTADO.md`](ESTADO.md) | Estado por artefacto y evidencia |
| [`docs/SECUENCIA.md`](docs/SECUENCIA.md) | Etapas, totales y diagrama |
| [`docs/LADDER.md`](docs/LADDER.md) | Las 14 Networks y las reglas de diseño |
| [`docs/COMUNICACION_OPC.md`](docs/COMUNICACION_OPC.md) | PLCSIM → NetToPLCSim → OPC → pantalla |
| [`docs/INFORME_TECNICO.md`](docs/INFORME_TECNICO.md) | Informe pedagógico anonimizado |
| [`ladder/Main.xml`](ladder/Main.xml) | Exportación del OB1 (14 Networks, FlgNet V5) |
| [`ladder/tags.tsv`](ladder/tags.tsv) | 37 tags del programa |
| [`pruebas/RESULTADOS.md`](pruebas/RESULTADOS.md) | Qué se probó, qué se observó y qué falta |
| [`evidencias/diagrama-tiempos.png`](evidencias/diagrama-tiempos.png) | Diagrama temporal propio del ciclo |
| [`evidencias/`](evidencias/) | Diagrama y resultados de validación offline |

## Estado en una línea

**COMPILADO** y **SIMULADO** según la documentación del autor; validación funcional
**parcial**, sin medición instrumentada del período. Ver [`ESTADO.md`](ESTADO.md).

## Cómo reproducir

1. Crear un proyecto V19 con CPU S7-1200 (1211C o similar).
2. Crear los 37 tags usando `ladder/tags.tsv` como mapa de nombres, tipos y direcciones.
3. Importar `ladder/Main.xml` en un OB1 vacío. La importación reemplaza el bloque
   completo; hacerlo en un proyecto de prueba.
4. Compilar. Es esperable una advertencia por salidas que la CPU 1211C no tiene.
5. Simular en PLCSIM y gobernar `Marcha` (`%M0.0`) y `Paro` (`%M0.1`) desde la tabla de
   observación.

La cadena OPC requiere software externo y una licencia vigente; ver
[`docs/COMUNICACION_OPC.md`](docs/COMUNICACION_OPC.md).

## Límites

- No se incluye el proyecto TIA ni el video de la simulación.
- No se incluyen capturas con datos de red del laboratorio.
- La comparación offline usa un intérprete propio; no sustituye a Siemens.
- El período de 42 s está verificado por diseño, no medido con instrumento.
