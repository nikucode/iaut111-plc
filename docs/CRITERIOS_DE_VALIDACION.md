# Criterios de validación

Estados usados en todo el repositorio. No son intercambiables.

| Estado | Significado | Evidencia mínima |
|---|---|---|
| **DISEÑADO** | La lógica, el mapa de señales y las transiciones están definidos por escrito | Documento de diseño y mapa de E/S |
| **COMPILADO** | TIA Portal compila el bloque sin errores | Registro de compilación con versión, fecha y advertencias |
| **SIMULADO** | Se ejecutó en PLCSIM y se observó comportamiento | Traza, captura o video con fecha y versión |
| **VALIDADO** | Se ejecutaron pruebas repetibles contra el modelo o hardware y se conservaron resultados | Conjunto de pruebas con criterio de aceptación y evidencia |

## Reglas de atribución

1. Un estado se aplica a un **artefacto y versión concretos**, no a la tarea completa.
2. Una compilación histórica no se presenta como reproducción actual.
3. Una advertencia de compilación se documenta; no se omite.
4. Una simulación parcial no se presenta como validación funcional.
5. Una entrega en el aula virtual no acredita funcionamiento.
6. Los resultados obtenidos con un intérprete propio no sustituyen la semántica de Siemens.

## Plantilla de afirmación

```text
Artefacto: <bloque o documento>
Versión:   <hash o fecha>
Entorno:   <TIA / PLCSIM / Factory I/O / modelo>
Prueba:    <qué se hizo>
Resultado: <observado>
Límite:    <qué no demuestra>
```

## Aplicación en este repositorio

| Trabajo | Diseñado | Compilado | Simulado | Validado |
|---|---|---|---|---|
| Tarea 3 — 18 Networks | Sí | Sí (registro histórico) | No | No |
| Tarea 4 — 14 Networks | Sí | Sí (documentado) | Sí (documentado) | Parcial, no instrumentado |
| Dosificadora — serial 31 Networks | Sí | Sí (registro histórico) | Parcial (3 extracciones de purga) | No |

## Diferencia entre prueba offline y prueba real

Una prueba offline recorre el grafo del Ladder con un intérprete propio. Sirve para
detectar errores de lógica y regresiones, pero no reproduce:

- el orden real del scan de Siemens;
- la semántica exacta de temporizadores y retentivos;
- la latencia de PLCSIM, NetToPLCSim y el proxy;
- el comportamiento mecánico del modelo 3D.

Por eso los resultados offline se etiquetan como tales y nunca como `VALIDADO`.
