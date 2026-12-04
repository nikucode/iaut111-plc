# Estado técnico — Tarea 4

Última revisión de esta ficha: 2026-12-04.

## Artefactos y estados

| Artefacto | Versión | Estado | Evidencia | Límite |
|---|---|---|---|---|
| Secuencia de 8 etapas | 42 s | DISEÑADO | `docs/SECUENCIA.md` | Sin medición instrumentada |
| Ladder `Main [OB1]` | 14 Networks | COMPILADO | Documentación del autor (0 errores, 1 advertencia) | No se conserva el registro de compilación |
| Simulación en PLCSIM | 14 Networks | SIMULADO | Documentación y video del autor (no incluido) | Evidencia visual, no registro crudo |
| Comparación offline v2/v3 | 16.803 scans | VERIFICADO OFFLINE | `evidencias/EQUIVALENCIA_V2_V3.txt` | Intérprete propio |
| Validación estructural | 309.980 comprobaciones | VERIFICADO OFFLINE | `evidencias/VALIDACION_OFFLINE.txt` | No sustituye Siemens |
| Cadena OPC y pantalla | PLCSIM + NetToPLCSim + KEPServerEX | SIMULADO | Documentación del autor | Licencia de evaluación vencida |
| Pruebas de falla y medición | — | NO EJECUTADO | — | — |

## Qué está comprobado

1. El Ladder tiene **14 Networks** y compila según la documentación del autor, con una
   advertencia por salidas inexistentes en la CPU configurada.
2. La secuencia recorre `E0 → E7 → E0` en PLCSIM, con rojo simultáneo en `E0` y `E4` y
   parpadeo peatonal.
3. La reorganización de 43 rungs en 14 Networks conserva el comportamiento lógico en
   16.803 ciclos simulados con un intérprete propio.
4. La cadena PLCSIM → NetToPLCSim → KEPServerEX → Quick Client → pantalla reflejó el
   estado del PLC.

## Qué no está comprobado

- El período real de 42 s no se midió con un instrumento.
- No se probó la caída del servidor OPC ni la reconexión de la pantalla.
- `Marcha` y `Paro` no se comandaron desde la pantalla.
- No se documentó el comportamiento exacto de las luces al pulsar `Paro` en cada etapa.
- No hay montaje con hardware real: la CPU no tiene todas las salidas usadas.
- La simulación no se repitió para esta publicación; se cita la evidencia del autor.

## Integridad de los archivos publicados

| Archivo | SHA-256 |
|---|---|
| `ladder/Main.xml` | `A16959C451539A337640D724C3FE2A2E629D9CB0E1264149301AA9222E9CCCF5` |
| `ladder/tags.tsv` | `5D84DE63D70CDFF1836EE3A6D25DB2136037A471B96289CED6AADDEC88C92DFB` |
| `evidencias/VALIDACION_OFFLINE.txt` | `E27C43A435122508AB5790F57FE03B256681B8DF4F9BB2C169B6524ED0DD5404` |
| `evidencias/EQUIVALENCIA_V2_V3.txt` | `BB3E43501EB5C77BDD6764945F06C4006F0CE68F1E92025DA010147714251C0A` |

`Main.xml` no contiene nombres, rutas ni direcciones de red. Es una exportación de
bloques, no un proyecto completo.

## Reproducibilidad

El Ladder y los tags son suficientes para reconstruir el programa en un proyecto V19
nuevo. `Main.xml` se importa como bloque; `tags.tsv` es un mapa para crear la tabla de
tags, no un archivo de importación de TIA. No permiten reproducir:

- la compilación histórica exacta (no hay log);
- el video de PLCSIM;
- la configuración de KEPServerEX (licencia vencida);
- la pantalla Infilink.

## Pendientes

1. Medir el período con una marca de tiempo del PLC.
2. Probar `Paro` en cada etapa y documentar las luces.
3. Probar caída y reconexión del servidor OPC.
4. Repetir la compilación y conservar el registro.
