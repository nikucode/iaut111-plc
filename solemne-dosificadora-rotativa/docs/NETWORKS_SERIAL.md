# Catálogo de Networks — variante serial

Representación didáctica propia de la exportación histórica de `Main [OB1]`: **31
Networks** y 155 rungs. Los títulos se contrastaron con la exportación y con el PDF de
10 páginas inspeccionado visualmente.

> No se publica el XML ni el PDF: la Network 1 contiene la llamada a `FC9000`, componente
> del curso. El PDF identifica `Programa_Base_Sin Logica`; por sí solo no acredita que
> este contenido sea idéntico al binario de `Recuperado_Solemne_3`.

| N.º | Título | Responsabilidad |
|---|---|---|
| 1 | Comunicación | Llamada a `FC9000`; no es código propio. |
| 2 | Inicio y control del scan | Detectar inicio y limitar transiciones por ciclo. |
| 3 | Arranque, parada y marcha | Enclavamiento operativo y prioridad de parada. |
| 4 | Reinicio después de un fallo | Limpiar fases y movimientos antes de recuperar. |
| 5 | Posición inicial y purga | Llevar estrella y bielas a reposo. |
| 6 | Espera y maniobras de producción | Armar llegada y habilitar movimientos seguros. |
| 7 | Confirmación de movimientos | Validar abandono y retorno de sensores. |
| 8 | Reset del contador | Limpiar el contador de posición. |
| 9 | Contador de posiciones | Contar retornos confirmados de la estrella. |
| 10 | Posiciones de llenado y salida | Comparar pasos de avance requeridos. |
| 11 | Cierre de movimientos | Cerrar bielas y giro por confirmación. |
| 12 | Extracción de salida | Habilitar evacuación tras el retorno. |
| 13 | Nivel mínimo y avisos | Pausar llenado y registrar timeout. |
| 14 | Temporizadores | Movimiento, asiento, llenado y evacuación. |
| 15 | Fin del llenado | Finalizar por sensor o respaldo temporal. |
| 16 | Fin de la evacuación | Confirmar asiento y cierre independiente. |
| 17 | Detección y prioridad de fallos | Emergencia y watchdogs. |
| 18 | Continuación de posición inicial | Corregir reposos pendientes. |
| 19 | Siguiente giro de purga | Decidir el siguiente avance de purga. |
| 20 | Siguiente extracción de purga | Decidir la siguiente extracción. |
| 21 | Giro hacia el llenado | Repetir avances hasta estación de llenado. |
| 22 | Giro hacia la salida | Repetir avances hasta estación de salida. |
| 23 | Salida de botella a espera | Volver a espera después de evacuar. |
| 24 | Paso de giro a salida | Entrar a extracción tras tres avances. |
| 25 | Paso de llenado a giro | Continuar después de llenar. |
| 26 | Paso de giro a llenado | Entrar a llenado tras dos avances y `X3`. |
| 27 | Paso de ingreso a giro | Continuar después del ingreso. |
| 28 | Ingreso de botella | Gobernar cinta y biela de entrada. |
| 29 | Fin de la purga | Cerrar los ocho pasos de limpieza. |
| 30 | Inicio de la purga | Inicializar la secuencia de limpieza. |
| 31 | Salidas de la máquina | Único escritor final de `Y0`–`Y6`. |

## Lectura funcional

```mermaid
flowchart LR
    A[Inicio] --> H[Posición inicial]
    H --> P[Purga de 8 posiciones]
    P --> E[Espera]
    E --> I[Ingreso]
    I --> G[Giro a llenado]
    G --> L[Llenado]
    L --> S[Giro a salida]
    S --> X[Extracción y evacuación]
    X --> E
    F[Fallo o emergencia] --> R[Reinicio controlado]
    R --> H
```

Las Networks 17 y 31 concentran seguridad lógica y mando final. Esto facilita comprobar
que ningún movimiento mecánico continúe después de un fallo y que cada salida tenga un
solo escritor.
