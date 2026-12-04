# Pruebas y resultados — Tarea 4

Separación estricta entre lo comprobado, lo observado y lo que solo se esperaba.

## Entorno

| Elemento | Detalle |
|---|---|
| TIA Portal | V19 |
| PLC | S7-1200, CPU 1211C DC/DC/DC (configurada, no física) |
| Simulador | S7-PLCSIM V19 |
| Programa | `Main [OB1]`, 14 Networks |

## Prueba 1 — Compilación

**Cómo:** importar el proyecto y compilar `Main [OB1]`.

**Resultado documentado:** 0 errores y 1 advertencia. La advertencia corresponde a
direcciones de E/S que no existen en la CPU configurada: el programa usa diez salidas
(`%Q0.0`–`%Q1.1`) y la 1211C no tiene esa cantidad de salidas integradas.

**Qué demuestra:** el bloque es coherente para TIA.
**Qué no demuestra:** que la secuencia funcione.
**Límite de esta publicación:** no se conserva el registro de compilación; el resultado
se cita de la documentación del autor.

## Prueba 2 — Secuencia en PLCSIM

**Cómo:** descargar a PLCSIM, CPU en RUN, tabla de observación, `Marcha = TRUE`.

**Resultado documentado:** el sistema recorre `E0 → E7 → E0`; se observan los dos
intervalos de rojo simultáneo y el parpadeo de los verdes peatonales.

**Qué demuestra:** el orden de etapas y las combinaciones de luces.
**Qué no demuestra:** el tiempo exacto. La evidencia era visual, no una medición.
**Límite:** el video no se incluye en el repositorio.

## Prueba 3 — Comparación offline

**Cómo:** comparar el grafo de `Main.xml` (14 Networks) contra la versión anterior de 43
Networks, simulando cables, estados y temporizadores en cada ciclo.

**Resultado:** `16.803` scans sin diferencias en estados, transiciones, salidas, `TON`,
prioridad marcha/paro, parada/reinicio, etapas inválidas y parpadeo.

Evidencia: [`../evidencias/EQUIVALENCIA_V2_V3.txt`](../evidencias/EQUIVALENCIA_V2_V3.txt).

**Qué demuestra:** la reorganización no cambió el comportamiento lógico.
**Qué no demuestra:** que compile ni que funcione en Siemens.
**Límite:** intérprete propio.

## Prueba 4 — Validación estructural

**Cómo:** recorrer el XML y verificar cables, `UId`, escritores únicos, tipos,
direcciones y el modelo de `TON` con tres ciclos de scan.

**Resultado:** `309.980` comprobaciones correctas. Con scan de 10 ms, los ciclos midieron
42.070 / 42.080 / 42.080 ms; con scan de 37 ms, 42.513 / 42.550 / 42.550 ms. La
cuantización del scan explica la diferencia con 42.000 ms.

Evidencia: [`../evidencias/VALIDACION_OFFLINE.txt`](../evidencias/VALIDACION_OFFLINE.txt).

**Qué demuestra:** coherencia estructural y temporal del modelo.
**Qué no demuestra:** semántica exacta de Siemens ni tiempos reales.

## Prueba 5 — OPC y pantalla

**Cómo:** PLCSIM → NetToPLCSim → KEPServerEX → Quick Client → Infilink.

**Resultado documentado:** los tags se leyeron y actualizaron con el ciclo; la pantalla
siguió la secuencia.

**Qué demuestra:** la cadena completa puede reflejar el estado del PLC.
**Qué no demuestra:** comportamiento ante fallas de red.

## Pruebas que no se hicieron

| Prueba | Por qué importa |
|---|---|
| Medición del período con instrumento | Los 42 s están verificados por diseño, no medidos |
| Caída del servidor OPC | No se sabe si la pantalla se reconecta |
| Escritura de marcha/paro desde la pantalla | Solo se usó para visualizar |
| Paro en cada etapa | No se documentó el estado exacto de las luces |
| Montaje con hardware real | La CPU no tiene todas las salidas usadas |

## Cómo repetir

```text
1. Crear un proyecto V19 con CPU S7-1200.
2. Crear los tags según ladder/tags.tsv e importar ladder/Main.xml en un OB1 vacío.
3. Compilar Main [OB1] y revisar los mensajes.
4. Iniciar S7-PLCSIM, descargar y poner la CPU en RUN.
5. Tabla de observación: Marcha = TRUE; revisar Etapa y salidas.
```

Si aparece la advertencia de E/S, es la misma documentada y no impide simular.

## Integridad de la evidencia

| Archivo | SHA-256 |
|---|---|
| `VALIDACION_OFFLINE.txt` | `E27C43A435122508AB5790F57FE03B256681B8DF4F9BB2C169B6524ED0DD5404` |
| `EQUIVALENCIA_V2_V3.txt` | `BB3E43501EB5C77BDD6764945F06C4006F0CE68F1E92025DA010147714251C0A` |

Ambos son salidas de herramientas propias; no son registros de TIA Portal.
