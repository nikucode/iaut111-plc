# Tarea 3 — Estacionamiento con PLC

Control de un estacionamiento de **16 cupos** con dos carriles (entrada y salida),
barreras, cintas transportadoras, emisores, removedores y cuatro displays numéricos.
Implementado en Ladder sobre un **Siemens S7-1200** con **TIA Portal V19**.

## Problema

El estacionamiento debe:

- admitir un vehículo solo si hay cupo y no hay otro tránsito pendiente;
- cobrar **700** por cada ingreso aceptado;
- impedir el ingreso con 16 vehículos y la salida con 0;
- abrir la barrera correspondiente durante **6 s**;
- mostrar ocupación, cupos, ingresos y ganancia del día en displays de 32 bits;
- permitir reiniciar las estadísticas diarias sin alterar la ocupación;
- dar prioridad a la salida cuando entrada y salida coinciden;
- no contar dos veces un mismo vehículo.

El enunciado completo es material del curso y no se reproduce aquí.

## Solución

Lógica **dirigida por eventos** en **18 Networks**:

1. Se detectan flancos de botones y sensores.
2. Una solicitud solo es válida si respeta límites y no hay otro tránsito.
3. La salida tiene prioridad; una entrada simultánea espera un ciclo.
4. Un `CTUD` mantiene la ocupación; un `CTU` cuenta los ingresos del día.
5. Dos temporizadores `TP` de 6 s gobiernan las barreras.
6. Las confirmaciones posteriores liberan el tránsito sin volver a contar.
7. Las salidas se escriben una sola vez por actuador.

```mermaid
flowchart LR
    A[Llegada o botón] --> B{¿Flanco nuevo?}
    B -- no --> Z[Ignorar]
    B -- sí --> C{¿Límite y tránsito OK?}
    C -- no --> Z
    C -- sí --> D[Solicitud]
    D --> E{¿Salida simultánea?}
    E -- sí --> F[Salida primero]
    E -- no --> G[Entrada]
    F --> H[CTUD y pulso de barrera]
    G --> H
    H --> I[Confirmación del sensor]
    I --> J[Liberar tránsito]
```

## Contenido de la carpeta

| Ruta | Contenido |
|---|---|
| [`ESTADO.md`](ESTADO.md) | Qué está diseñado, compilado y pendiente |
| [`docs/DISENO.md`](docs/DISENO.md) | Requisitos, arquitectura y mapa de señales |
| [`docs/LADDER.md`](docs/LADDER.md) | Explicación de las 18 Networks |
| [`ladder/tags.tsv`](ladder/tags.tsv) | 69 tags del programa |
| [`ladder/db/`](ladder/db/) | Bloques de datos exportados (contador y temporizadores) |
| [`escena/`](escena/) | Escena propia de Factory I/O 2.5.10 y ficha de procedencia |
| [`evidencias/vista-escena.png`](evidencias/vista-escena.png) | Vista embebida en la escena |
| [`pruebas/PLAN_PRUEBAS.md`](pruebas/PLAN_PRUEBAS.md) | 16 casos, todos pendientes |
| [`evidencias/COMPILACION_20261105.md`](evidencias/COMPILACION_20261105.md) | Extracto del registro de compilación |

## Estado en una línea

**COMPILADO** en una copia de trabajo (0 errores, 1 advertencia de E/S), **sin
simulación ni validación** registradas. Ver [`ESTADO.md`](ESTADO.md).

## Dependencias

- TIA Portal V19 y CPU S7-1200 (1211C en la configuración usada).
- `FC9000 MHJ-PLC-Lab-Function-S71200`, bloque de comunicación provisto por el curso.
  La Network 1 lo llama; **su cuerpo no se publica** y sin él el programa no compila
  de forma autónoma.
- Para pruebas: S7-PLCSIM y la escena de Factory I/O publicada. Su presencia no acredita
  una ejecución funcional; no se conserva una traza de simulación.

## Cómo leer el Ladder

`docs/LADDER.md` describe cada Network en lenguaje natural. El XML completo del OB1 no
se publica porque la Network 1 llama a un bloque de terceros y el XML no sería un
programa autónomo; publicar un fragmento parcial daría la falsa impresión de ser un
programa importable.
