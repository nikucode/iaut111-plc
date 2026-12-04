# Solemne — Dosificadora rotativa

Máquina de llenado con estrella de **8 posiciones** (45°), alimentación por cinta,
dosificación en la estación 2, extracción en la estación 5 y purga inicial. El control
corre en un **Siemens S7-1200** con **TIA Portal V19** y se comunica con un **modelo 3D
en el navegador** a través de PLCSIM y un puente de E/S: Factory I/O con su Web API, o
NetToPLCSim con un proxy S7 directo.

## Problema

La máquina debe:

- verificar posición y reposo antes de moverse;
- purgar las ocho posiciones al arrancar, sin botellas;
- admitir una botella, avanzar hasta llenado, dosificar y extraer;
- dosificar solo con botella presente, nivel suficiente y estrella alineada;
- terminar el llenado por sensor o por tiempo máximo;
- detener la alimentación si el nivel es bajo;
- permitir parada ordenada y emergencia con bloqueo;
- no mover la estrella con bielas extendidas ni llenar mientras gira.

La guía completa es material del curso y no se reproduce.

## Arquitectura

```text
TIA Portal V19 → S7-PLCSIM
        ↕ driver S7-PLCSIM          (o NetToPLCSim:102)
Factory I/O + Web API :7410        (o proxy S7 directo)
        ↕ HTTP /api
proxy Node.js :8080
        ↕ HTTP
modelo HTML en el navegador
```

- **PLC:** S7-1200, CPU `6ES7 211-1AE40-0XB0` V4.1, rack 0, slot 1.
- **Señales:** 18 E/S oficiales (`X0–X7`, `Inicio`, `Parada`, `Emergencia`, `Y0–Y6`).
- **Programa:** `Main [OB1]`; la Network 1 llama al bloque de comunicación `FC9000` del
  curso y se conserva intacta.
- **Modelo:** estrella, bielas, cintas, estanque y botellas, con modos de llegada
  continua, aleatoria, escasa y manual.

## Versión de referencia

La entrega se identifica con la carpeta `Recuperado_Solemne_3`. Su `.ap19` y su
`System/PEData.plf` son **idénticos** a los de la copia `Entrega_Serial_Original`, que fue
la descargada a PLCSIM el 2026-12-03. Es una variante **serial** de 31 Networks: una
botella por ciclo, sin estaciones concurrentes.

Las variantes concurrentes y compactas existen como propuestas de diseño, pero **no
fueron la versión entregada** y no se presentan como solución final.

## Contenido

| Ruta | Contenido |
|---|---|
| [`ESTADO.md`](ESTADO.md) | Qué está acreditado y qué no |
| [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md) | Capas, bloques y flujo de datos |
| [`docs/SECUENCIA_Y_ESTADOS.md`](docs/SECUENCIA_Y_ESTADOS.md) | Fases, purga, interlocks y temporizadores |
| [`docs/MAPA_SENALES.md`](docs/MAPA_SENALES.md) | 18 señales oficiales y polaridades |
| [`docs/COMUNICACION_Y_MODELO.md`](docs/COMUNICACION_Y_MODELO.md) | PLCSIM, proxy y modelo 3D |
| [`docs/PUESTA_EN_MARCHA.md`](docs/PUESTA_EN_MARCHA.md) | Procedimiento paso a paso |
| [`docs/PRUEBAS_Y_RESULTADOS.md`](docs/PRUEBAS_Y_RESULTADOS.md) | Resultados por versión y límites |
| [`docs/LECCIONES.md`](docs/LECCIONES.md) | Aprendizajes de comunicación y estado |
| [`docs/NETWORKS_SERIAL.md`](docs/NETWORKS_SERIAL.md) | Catálogo propio de las 31 Networks seriales |
| [`escena/`](escena/) | Panel puente propio: 11 entradas, 7 salidas y ficha de procedencia |
| [`evidencias/README.md`](evidencias/README.md) | Procedencia y alcance de imágenes, traza y resultados |

## Estado en una línea

**COMPILADA** (0 errores, 1 advertencia) y **SIMULADA parcialmente** (tres
extracciones de purga registradas); **no validada**. Ver [`ESTADO.md`](ESTADO.md).

## Qué no se incluye

- Proyecto TIA, respaldos, `PEData.plf` ni binarios.
- `FC9000`, plantillas, modelo 3D original ni HTML del curso.
- Video de la entrega y PDF de Networks. El PDF se inspeccionó visualmente, pero no se
  redistribuye porque incluye la Network 1 y la llamada a `FC9000`.
- Credenciales, rutas locales o nombres de personas.

El binario del proyecto contiene datos del equipo donde se guardó; por eso no se publica.
La escena publicada representa únicamente el puente de señales; no contiene la mecánica
3D, que depende del modelo HTML externo.
