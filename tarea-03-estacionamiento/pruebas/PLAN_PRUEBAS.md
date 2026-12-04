# Plan de pruebas — Tarea 3

**Estado global: PENDIENTE.** Ningún caso fue ejecutado. Este documento es el plan
diseñado antes de la compilación y no debe leerse como resultados.

## Preparación

| # | Verificación | Estado |
|---|---|---|
| 0.1 | El proyecto compila sin errores | HECHO (registro 2026-11-05) |
| 0.2 | Las direcciones no se superponen | Revisado en diseño; sin verificación en TIA |
| 0.3 | Los contadores usan instancias independientes | Revisado en diseño |
| 0.4 | Los dos `TP` de barrera usan DB independientes | Revisado en diseño |
| 0.5 | La tabla de observación muestra ocupación, ingresos, cupos y ganancia | PENDIENTE |

## Casos

### Básicos

| ID | Acción | Resultado esperado | Estado |
|---|---|---|---|
| P01 | Inicializar con ocupación 0 | Vacío ON, cupos 16, resto OFF | PENDIENTE |
| P02 | Generar una entrada válida | Ocupación 1, ingresos 1, ganancia 700 | PENDIENTE |
| P03 | Mantener el sensor de entrada en 1 | Solo un conteo | PENDIENTE |
| P04 | Generar una salida válida | Ocupación −1; ingresos y ganancia sin cambio | PENDIENTE |
| P05 | Activar entrada | Barrera de entrada activa 6 s | PENDIENTE |
| P06 | Activar salida | Barrera de salida activa 6 s | PENDIENTE |

### Límites

| ID | Acción | Resultado esperado | Estado |
|---|---|---|---|
| P07 | Alcanzar 16 vehículos | Lleno ON, cupos 0 | PENDIENTE |
| P08 | Intentar ingresar con 16 | Ningún acumulador cambia | PENDIENTE |
| P09 | Intentar salir con 0 | Ocupación permanece en 0 | PENDIENTE |
| P10 | Pasar de 16 a 15 por salida | Lleno OFF, disponible ON | PENDIENTE |

### Reinicios

| ID | Acción | Resultado esperado | Estado |
|---|---|---|---|
| P11 | Reiniciar ingresos | Ingresos 0; ocupación y ganancia sin cambio | PENDIENTE |
| P12 | Reiniciar ganancia | Ganancia 0; ocupación e ingresos sin cambio | PENDIENTE |
| P13 | Reiniciar estadísticas con vehículos dentro | Ocupación se conserva | PENDIENTE |

### Simultaneidad y solicitudes

| ID | Acción | Resultado esperado | Estado |
|---|---|---|---|
| P14 | Entrada y salida en el mismo instante | Salida primero; no hay CU y CD simultáneos | PENDIENTE |
| P15 | Solicitud de entrada con 16 y luego una salida | No supera 16; la solicitud rechazada no se encola | PENDIENTE |
| P16 | Segunda solicitud con barrera abierta | Se rechaza o espera según el diseño documentado | PENDIENTE |

## Procedimiento

1. Abrir una copia descartable del proyecto con `FC9000` y compilar `Main [OB1]`.
2. Iniciar S7-PLCSIM y descargar. CPU en RUN.
3. Abrir la tabla de observación con ocupación, ingresos, ganancia, cupos y estados.
4. Ejecutar los casos en orden, uno por vez, registrando el valor observado.
5. Para cada caso, guardar captura y una nota con fecha, versión y resultado.

## Criterio de aceptación

Un caso se marca `APROBADA` solo si el resultado observado coincide con el esperado y
existe evidencia guardada. Un caso con comportamiento distinto se marca `FALLIDA` y se
documenta la corrección. Una revisión mental no cuenta como prueba.

## Evidencia mínima por caso

- Captura de la tabla de observación o de la escena.
- Identificación de la versión del programa (hash o fecha).
- Nota breve con el resultado y cualquier corrección aplicada.

## Riesgos conocidos

- La CPU 1211C no tiene 20 salidas integradas; la simulación puede omitir algunas.
- La polaridad de las barreras es inferida y debe comprobarse visualmente.
- El modelo puede comportarse distinto si la escena no es la original del curso.
