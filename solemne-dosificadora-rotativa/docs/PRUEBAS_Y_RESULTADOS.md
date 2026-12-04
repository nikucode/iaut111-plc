# Pruebas y resultados

Este documento separa **diseño**, **compilación**, **simulación** y **validación**. Una
cosa es que TIA compile y otra muy distinta es que la máquina funcione de forma
repetible.

## 1. Versión de referencia

| Dato | Valor |
|---|---|
| Carpeta entregada | `Recuperado_Solemne_3` |
| `.ap19` | 151.384 bytes; SHA-256 `68F243ACC8D3EC55787EB3035F90E31FE98E22069EAC739B4BE1FE902AE21C04` |
| `System/PEData.plf` | SHA-256 `8697BFCF5071AF2FD2320B55E68531DC88E9C191FFBA22FB9D0380C95DB4D481` |
| Identidad | Iguales a `Entrega_Serial_Original`, descargada a PLCSIM el 2026-12-03 |
| Linaje | Variante **serial** de 31 Networks; una botella por ciclo |

El binario no se reexportó. Por eso el **contenido lógico final** se marca
`NO VERIFICADO`, aunque su identidad con la copia descargada sí está comprobada por
hash.

## 2. Compilación

| Dato | Valor |
|---|---|
| Fecha | 2026-11-29 |
| Artefacto | Variante serial refinada: 31 Networks, 155 rungs, 8 fases, 43 tags internos, 5 DB |
| Resultado | **0 errores, 1 advertencia** |
| Advertencia | `Inputs or outputs are used that do not exist in the configured hardware.` |
| Guardado | `Project.Save` confirmado por API |
| Descarga | 2026-12-03 a PLCSIM V19, CPU en RUN |

La importación de los siete XML fue aceptada y aplicada tras `CommitOnDispose`. El
precommit preservó `FC9000`, los 18 tags oficiales y la tabla `P0_IQ`. `Main [OB1]` y
`DB301–DB305` compilaron.

**Qué demuestra:** coherencia estructural del bloque y del proyecto.
**Qué no demuestra:** funcionamiento, tiempos ni secuencia.

El registro es histórico. No se repitió la compilación para esta publicación.

## 3. Simulación registrada — 2026-12-03

Traza `traza.jsonl`, 27 filas, 13.008 bytes. La CPU estaba en RUN y el modelo conectado.

### Lo que muestra

| Movimiento | `Y1` activo | `X1` sube tras la orden | Resultado |
|---|---|---|---|
| 1.ª extracción | 1,497 s | 1,436 s | Completa |
| 2.ª extracción | 1,561 s | 1,409 s | Completa |
| 3.ª extracción | 4,421 s | 4,557 s | Supera la vigilancia y la secuencia se detiene |

- Los pasos de estrella (`Y0`) duraron entre 0,96 y 0,99 s, coherentes con 0,9 s por
  paso.
- En la tercera extracción, `Y1` cayó a los 4,42 s y `X1` recién subió 136 ms después.
  La secuencia no volvió a avanzar.
- `T_Movimiento = 3 s` es correcto para un movimiento de 1,5 s. Se descartó ampliarlo a
  5 s: el problema no era el umbral.

### Lo que **no** muestra

- `X2`, `X3` y `X4` permanecieron en 0 durante toda la traza.
- `Y5` y `Y6` nunca se activaron.
- No hubo botellas, llenado, dosificación ni extracción de producto.
- La traza corresponde a **pasos de purga/evacuación**, no a un ciclo de producción.

Por eso el resultado se clasifica como **SIMULADO PARCIAL**, no como validación del
proceso.

### Sobre la causa del tercer movimiento

La explicación más consistente es que la pestaña del modelo pasó a segundo plano y el
navegador frenó el worker que actualiza la mecánica. El `LEEME` del modelo ya advierte
que la conexión tiene del orden de 100 ms de demora. No se hizo un experimento aislado
que demuestre que esa sea la **única** causa; queda como hipótesis principal.

## 4. Validación offline

| Dato | Valor |
|---|---|
| Comprobaciones | 594.198 |
| Fallos | 0 |
| Trazas equivalentes | 54 |
| Intervalos de scan | 10 ms y 37 ms |
| Alcance | Grafo Ladder, cables, escritores únicos, tipos, direcciones y modelo de timers |

**Qué demuestra:** la reorganización de 49 a 31 Networks conserva la lógica y las trazas
observables del candidato anterior.
**Qué no demuestra:** semántica exacta de Siemens, tiempos reales ni comportamiento del
modelo 3D.

## 5. Resultados históricos por variante

| Variante | Estado | Resultado | ¿Entregada? |
|---|---|---|---|
| Serial 31 Networks | COMPILADA + SIMULACIÓN PARCIAL | 0 errores/1 advertencia; 594.198 checks; 3 extracciones de purga | **Sí** (linaje) |
| Concurrente R2 | OFFLINE | 234.259 checks, 0 fallos, 32 Networks, 147 rungs; 14 botellas y ocupación máxima 5 en el modelo offline | No |
| Compacta | OFFLINE | 12 Networks, 23 tags, validación estructural | No |
| Serial mejorada | BLOQUEADA | Regresión posible en el fin de evacuación con latencia | No |

Las variantes concurrente, compacta y robusta son **propuestas**, no la solución
entregada. No se presentan como resultado final ni se mezclan sus métricas con las de la
variante serial.

## 6. Pruebas pendientes

| Prueba | Por qué importa |
|---|---|
| Purga completa de 8 posiciones | La traza solo cubre tres extracciones |
| Ingreso de botella y confirmación de `X5` | No aparece en la traza |
| Llenado por `X2` y por `T_Llenado` | No se activaron `Y5`/`Y6` |
| Extracción con botella y evacuación | Solo se probó en vacío |
| Medición de volumen | No hay instrumento ni registro |
| Parada y emergencia en cada fase | No se documentó el estado exacto de las salidas |
| Nivel bajo (`X7 = 0`) durante llenado | No se forzó |
| Fallo de `X0`, `X1`, `X3`, `X4`, `X5` | El modelo no los simula |
| Pérdida de comunicación | El proxy no tiene watchdog |
| 10 o más ciclos sostenidos | La traza tiene tres movimientos |
| Montaje con hardware real | Todo lo anterior es simulación |

## 7. Conclusión

| Estado | Aplica a |
|---|---|
| **DISEÑADO** | Arquitectura, fases, interlocks y mapa de señales |
| **COMPILADO** | Variante serial de 31 Networks, registro 2026-11-29 |
| **SIMULADO PARCIAL** | Tres extracciones de purga el 2026-12-03 |
| **VALIDADO** | **No** |
| **Networks finales del binario** | **NO VERIFICADO** |
| **Vínculo compilación ↔ binario entregado** | Indirecto: identidad de hashes con la copia descargada, sin reexportación |

Una entrega académica no acredita funcionamiento. La evidencia disponible permite
afirmar que la variante compila y que la purga avanzó tres pasos; no permite afirmar que
la dosificadora produzca botellas correctas de forma sostenida.
