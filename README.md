# IAUT111 — Laboratorio de PLC

Material pedagógico de tres trabajos de laboratorio resueltos con **Siemens S7-1200**,
**TIA Portal V19** y **S7-PLCSIM**, más un modelo 3D interactivo para la dosificadora.
El objetivo no es solo mostrar el programa: cada carpeta explica el problema, la
arquitectura, el Ladder, lo que se comprobó y lo que quedó pendiente.

> **Criterio central:** compilar no es funcionar. Los estados `DISEÑADO`, `COMPILADO`,
> `SIMULADO` y `VALIDADO` se usan con el significado estricto de
> [`docs/CRITERIOS_DE_VALIDACION.md`](docs/CRITERIOS_DE_VALIDACION.md).

## Trabajos incluidos

| Carpeta | Tema | Estado técnico | Evidencia publicada |
|---|---|---|---|
| [`tarea-03-estacionamiento/`](tarea-03-estacionamiento/) | Estacionamiento de 16 cupos con dos carriles, barreras y displays | COMPILADO (histórico: 0 errores, 1 advertencia); P01–P16 pendientes | Extracto del registro de compilación |
| [`tarea-04-semaforo/`](tarea-04-semaforo/) | Semáforo de dos vías con ciclo de 42 s y pasos peatonales | COMPILADO y SIMULADO (documentado); validación parcial | Ladder, mapa de tags y resultados de validación offline |
| [`solemne-dosificadora-rotativa/`](solemne-dosificadora-rotativa/) | Dosificadora rotativa de 8 posiciones con modelo 3D | COMPILADO (variante serial); SIMULACIÓN PARCIAL; versión final no validada | Documentación de ingeniería y resultados históricos |

Ninguna de las tres carpetas incluye proyectos TIA (`.ap19`, `.zap19`), binarios de
PLCSIM, videos ni PDF originales. Las razones están en
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Estructura

```text
.
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── ENTORNO_DE_TRABAJO.md
│   ├── CRITERIOS_DE_VALIDACION.md
│   └── REFERENCIAS.md
├── tarea-03-estacionamiento/
│   ├── README.md
│   ├── ESTADO.md
│   ├── docs/          diseño y Ladder
│   ├── ladder/        tags y bloques de datos
│   ├── pruebas/       plan pendiente
│   └── evidencias/    extracto de compilación
├── tarea-04-semaforo/
│   ├── README.md
│   ├── ESTADO.md
│   ├── docs/          secuencia, Ladder, comunicación e informe
│   ├── ladder/        Main.xml y tags.tsv
│   └── pruebas/       resultados y límites
└── solemne-dosificadora-rotativa/
    ├── README.md
    ├── ESTADO.md
    └── docs/          arquitectura, señales, secuencia, comunicación, pruebas
```

## Qué se puede reproducir con este repositorio

- Reconstruir el Ladder de Tarea 4 importando `ladder/Main.xml` y creando los tags de
  `ladder/tags.tsv` en un proyecto V19 nuevo.
- Revisar el diseño de Tarea 3, sus 69 tags y sus tres bloques de datos exportados.
- Estudiar la arquitectura y el procedimiento de puesta en marcha de la dosificadora,
  aunque su lógica final solo existe en el proyecto TIA del autor y no se publica.

## Qué no se puede reproducir

- La compilación histórica de Tarea 3 no se repite hoy: no se incluye el proyecto base
  ni el bloque `FC9000` del que depende su Network 1.
- Las pruebas de PLCSIM, Factory I/O y OPC de Tarea 4 no se incluyen como registros
  crudos; se resumen en [`pruebas/RESULTADOS.md`](tarea-04-semaforo/pruebas/RESULTADOS.md).
- La dosificadora no incluye binarios ni el modelo 3D original del curso.

## Autoría y licencia

Contenido y código propios publicados bajo el alias **nikucode**.
No se ha aplicado todavía una licencia; la recomendación está en
[`CONTRIBUTING.md`](CONTRIBUTING.md#licencia-propuesta). Hasta que exista una licencia
explícita, el material no concede derechos de reutilización.
