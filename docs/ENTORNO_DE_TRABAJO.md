# Entorno de trabajo

Configuración usada durante el desarrollo. No es una receta única: cualquier versión
compatible de TIA Portal puede abrir los XML exportados, pero los resultados pueden variar.

## Software

| Herramienta | Versión / configuración | Uso |
|---|---|---|
| TIA Portal | V19 | Programación LAD, compilación, exportación/importación |
| S7-PLCSIM | V19 | CPU virtual |
| STEP 7 / Openness | API V19 | Exportación e importación automatizada |
| NetToPLCSim | 1.2.5.0 | Publica la CPU virtual en la red local (puerto 102) |
| KEPServerEX | 7 | Servidor OPC para la pantalla |
| Node.js | 26.x | Proxy `proxy_s7.js` de la dosificadora |
| NodeS7 | — | Driver S7 para el proxy |
| Infilink | — | Pantalla de visualización del semáforo |
| Factory I/O | — | Puente de E/S entre PLCSIM y el modelo HTML |

## Hardware de referencia

| Elemento | Valor |
|---|---|
| CPU | Siemens S7-1200, `6ES7 211-1AE40-0XB0` V4.1 (CPU 1211C) |
| Rack / slot | 0 / 1 |
| E/S declaradas | Tarea 3: 11 entradas y 20 salidas Bool + 4 displays `DInt`; Tarea 4: 10 salidas Bool; dosificadora: 11 entradas y 7 salidas Bool |
| E/S integradas en la CPU | Menos que las declaradas; de ahí la advertencia de TIA |

En Tarea 3 y Tarea 4 la CPU es **simulada**. En la dosificadora se usa el modelo 3D del
curso, no una máquina física. Las direcciones de PLC son las que declaran los programas,
no la cantidad de bornes físicos de una 1211C.

## Observaciones de reproducibilidad

- La licencia de evaluación del driver Siemens de KEPServerEX usada en Tarea 4 venció el
  2026-11-23. La cadena OPC puede repetirse con otra licencia o con otro servidor.
- La CPU 1211C configurada no tiene todas las salidas físicas que usan los programas de
  Tarea 3 y Tarea 4. Por eso TIA emite una advertencia de E/S inexistentes; no impide
  simular, pero en un montaje real habría que ajustar el hardware.
- La dosificadora depende de un bloque `FC9000` provisto por el curso y de un modelo 3D
  con su propio proxy. Ninguno de los dos se distribuye aquí.
