# Lecciones aprendidas

## 1. La comunicación se depura por eslabones

La cadena tiene cinco piezas y un fallo en cualquiera se parece a un fallo de programa.
En la sesión del 2026-12-03, `Inicio` no movía salidas: el driver S7-PLCSIM estaba
desconectado. Tras reconectar, `IB0 = 2#1010_0001` coincidió con `X0`, `X5` y `X7`, y
`Y4` respondió.

**Regla:** antes de tocar el Ladder, comprobar `GET /api/tags`, el estado del driver y
una salida forzada. Un `503` o un `IB0` incoherente descartan el programa como causa.

## 2. Los sensores son niveles, no eventos

`X0`, `X1` y `X5` pueden permanecer en 1 durante toda la ventana de alineación o reposo.
Si el Ladder los trata como pulsos, la máquina avanza dos pasos o inserta dos botellas.

**Regla:** una memoria de flanco por señal y esperar la caída previa antes de aceptar el
siguiente evento. Los tiempos fijos no sustituyen al flanco: la latencia del enlace
desplaza las ventanas.

## 3. El watchdog no se amplía para esconder latencia

`T_Movimiento = 3 s` es correcto para un movimiento de 1,5 s. Cuando la tercera
extracción duró 4,42 s, la tentación fue subir el umbral a 5 s. Eso habría ocultado el
síntoma sin corregir la causa.

**Regla:** un timeout debe superar el movimiento normal con margen, no cubrir una
anomalía. Si vence, hay que diagnosticar el enlace o la mecánica, no relajar el umbral.

## 4. El estado residual es parte del diseño

Una parada a mitad de dosis deja una botella parcial. Una emergencia puede dejar una
biela fuera de reposo. Un contador de posición no es confiable tras un corte.

**Regla:** la purga reconstruye la posición y no se declara terminada por timeout. El
home verifica `X0`, `X1` y `X5` antes de mover la estrella. No hay rearranque automático
tras emergencia.

## 5. La sincronización importa más que la velocidad

El cuello de botella no es la comunicación de 15 ms: es la mecánica. El llenado tarda
unos 3 s y el avance a salida otros 2,7 s. Optimizar el proxy no compensa una secuencia
mal ordenada.

**Regla:** primero asegurar el orden y la exclusividad de movimientos; después medir.

## 6. Una sola bobina por actuador

Si dos ramas escriben `Y0`, gana la última del scan y el diagnóstico se vuelve
imposible. La consolidación final de salidas permite razonar sobre una sola ecuación por
actuador.

**Regla:** las fases activan peticiones internas; un bloque final decide las salidas. La
emergencia domina sobre cualquier petición.

## 7. IQ contra M no es un detalle

En modo IQ, el hardware o PLCSIM puede sobrescribir `%I` cuando se fuerza una entrada
desde TIA. En modo M, las entradas viven en `%M` y el forzado es estable.

**Regla:** si `X1`, `X5` o `X7` aparecen en falso con el modelo en verde, probar el modo
M antes de cambiar la lógica. Documentar qué modo usa cada prueba.

## 8. La pestaña en segundo plano altera la prueba

El navegador limita los timers de las pestañas ocultas. El worker del modelo se frena y
los movimientos se alargan. La traza es consistente con esa explicación, aunque no se
aisló como causa única.

**Regla:** mantener el modelo en primer plano y no abrir TIA durante una prueba que se
quiera registrar. Si la pestaña se oculta, la medición no es válida.

## 9. Compilar no es funcionar; entregar tampoco

La variante serial compiló con 0 errores y 1 advertencia, se guardó y se descargó. Aun
así, la traza solo cubre tres extracciones de purga, sin botellas ni llenado.

**Regla:** cada afirmación se ata a un artefacto, una versión, un entorno y un resultado.
`DISEÑADO`, `COMPILADO`, `SIMULADO` y `VALIDADO` no son sinónimos. Una entrega en el aula
virtual no acredita funcionamiento.

## 10. Las propuestas no son la entrega

La variante concurrente prometía más producción, pero perdía dosis ante paradas. La
compacta reducía Networks sin probarse en TIA. La robusta introdujo una regresión en la
evacuación con latencia.

**Regla:** no mezclar métricas de variantes descartadas con la versión entregada. Si no
se puede vincular un resultado con el binario final, se marca `NO ACREDITADO`.

## 11. Documentar lo que falta es parte del resultado

La lista de pruebas pendientes es tan importante como la de pruebas hechas. Sin ella, un
lector podría confundir una compilación histórica con una puesta en marcha verificada.

**Regla:** cada documento declara qué demuestra y qué no. Un límite explícito vale más
que una afirmación sin evidencia.
