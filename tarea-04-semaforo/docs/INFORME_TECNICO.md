# Informe técnico — Semáforo de dos vías

Versión pedagógica y anonimizada del informe de laboratorio. No reproduce el documento
original ni sus anexos.

## 1. Objetivo

Programar el control de un cruce de dos avenidas con señalización vehicular y peatonal,
respetando los totales de tiempo del enunciado y garantizando que nunca haya dos verdes
vehiculares enfrentados.

## 2. Método

1. **Interpretar el enunciado:** totales por avenida, ciclo de 42 s, peatonales y
   prioridad de paro.
2. **Repartir el ciclo:** convertir los totales en ocho etapas con duración explícita.
3. **Elegir la representación:** una marca `Etapa` y un `TON` por etapa.
4. **Resolver el scan:** copiar `Etapa` a `EtapaScan` al inicio para que una transición
   no use un valor que cambió más adelante en el mismo ciclo.
5. **Separar responsabilidades:** 14 Networks, una por función o grupo de salidas.
6. **Verificar por capas:** compilación, simulación, comparación offline y comunicación.

## 3. Decisiones de implementación

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Ocho etapas con `TON` | Un único temporizador con comparaciones | Más legible y fácil de ajustar |
| `EtapaScan` | Leer `Etapa` en cada rung | Evita saltos dobles en el mismo scan |
| Un solo escritor por bobina | Varias Networks escribiendo la misma `Q` | Evita que la última gane y oculte errores |
| Marcha enclavada | Mantener el pulsador | La simulación se controla desde una marca |
| Paro como condición negada | Paro como bobina de reset | El paro debe dominar aunque marcha siga activa |
| Parpadeo con dos `TON` | Un solo `TON` con flanco | Fases complementarias más simples de verificar |

## 4. Resultados

| Prueba | Resultado documentado | Alcance |
|---|---|---|
| Compilación en TIA V19 | 0 errores, 1 advertencia de E/S | Coherencia del bloque, no funcionamiento |
| Secuencia en PLCSIM | E0→E7→E0; rojos simultáneos; parpadeo | Evidencia visual, sin medición |
| Comparación v2/v3 | 16.803 scans sin diferencias | Intérprete propio |
| Validación estructural | 309.980 comprobaciones | Grafo XML y modelo de `TON` |
| OPC + pantalla | Tags leídos y pantalla sincronizada | Sin pruebas de falla |

La advertencia de compilación es esperada: el programa usa diez salidas y la CPU 1211C
configurada no tiene esa cantidad de salidas integradas.

## 5. Discusión

**Compilar no es funcionar.** Un bloque puede compilar sin errores y aun así tener dos
escritores sobre la misma marca o una transición que se evalúa dos veces. La compilación
detecta consistencia estructural, no comportamiento.

**El orden del scan importa.** Sin `EtapaScan`, una transición podía leer una etapa ya
modificada por un rung anterior. La copia al inicio del ciclo hace determinista la
evaluación.

**La comparación offline no reemplaza a Siemens.** El intérprete propio modela `TON` de
forma simplificada y no reproduce la latencia de PLCSIM ni del servidor OPC. Sirve para
detectar regresiones lógicas, no para certificar tiempos.

**La cadena de comunicación se depura por partes.** Si NetToPLCSim no encuentra la CPU,
el problema suele estar en el adaptador; si la pantalla no muestra nada, suele ser un tag
sin asociar o un proyecto sin guardar. Aislar cada eslabón ahorra tiempo.

## 6. Limitaciones

- El período de 42 s no se midió con instrumento.
- No se probó la caída del servidor OPC.
- No se comandó marcha/paro desde la pantalla.
- No se documentó el estado exacto de las luces al pulsar paro en cada etapa.
- No hay montaje físico; la CPU carece de algunas salidas usadas.
- La licencia de evaluación del driver OPC venció el 2026-11-23.

## 7. Conclusiones

El programa cumple la estructura temporal del enunciado y la exclusividad de verdes
vehiculares según el diseño y la simulación documentada. La evidencia disponible permite
afirmar **COMPILADO** y **SIMULADO**; no permite afirmar **VALIDADO** en el sentido
estricto de pruebas repetibles con medición.

## 8. Aprendizajes

1. Una sola fuente de verdad para el estado simplifica todas las transiciones.
2. Un solo escritor por salida hace diagnosticable el Ladder.
3. Los temporizadores necesitan instancias independientes.
4. La simulación y la compilación responden preguntas distintas.
5. Las pruebas que no se hicieron deben quedar escritas.
