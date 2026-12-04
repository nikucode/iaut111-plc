# Puesta en marcha

Procedimiento para llevar la variante serial desde el proyecto TIA hasta el modelo 3D.
No es una receta certificada: los pasos de hardware y de seguridad deben adaptarse a un
montaje real.

## 1. Antes de energizar

| Verificación | Criterio |
|---|---|
| Proyecto correcto | La copia descartable corresponde a la versión que se quiere probar |
| Network 1 | La llamada a `FC9000` sigue presente; no se borra ni se reemplaza |
| Compilación | 0 errores; la advertencia de E/S se acepta de forma explícita |
| CPU | S7-1200 configurada, rack 0, slot 1 |
| E/S | El driver y el programa usan el mismo mapa (`IQ` o `M`) |
| Emergencia | Físicamente liberada antes de dar marcha |
| Máquina | Sin botellas, bielas en reposo, estrella alineada |

La advertencia esperada es:

> `Inputs or outputs are used that do not exist in the configured hardware.`

No impide simular, pero en un montaje real obliga a ampliar hardware o remapear.

## 2. Arranque de la simulación

1. Abrir la copia descartable en TIA Portal V19.
2. Compilar `Main [OB1]` y revisar la lista de mensajes.
3. Iniciar S7-PLCSIM y descargar.
4. Poner la CPU en **RUN**.
5. Abrir la tabla de observación con `X0–X7`, `Inicio`, `Parada`, `Emergencia` y
   `Y0–Y6`.
6. Arrancar Factory I/O, poner la escena en **Play** y habilitar la Web API
   (`app.web_server = True`).
7. Ejecutar el proxy (`node proxy.js` o `node proxy_s7.js <IP>`).
8. Abrir `http://localhost:8080` y pulsar **Conectar**.
9. Comprobar que los 18 tags aparecen y que el estado del PLC coincide con el modelo.

## 3. Comprobaciones antes de producir

| Prueba | Acción | Resultado esperado |
|---|---|---|
| Alineación | Observar `X0` | 1 con la estrella detenida |
| Reposo | Observar `X1` y `X5` | 1 con las bielas recogidas |
| Nivel | Observar `X7` | 1 si hay agua suficiente |
| Entrada | Forzar `X4` | La cinta se detiene y se arma el ingreso |
| Salida | Forzar `Y0` | La estrella avanza un paso y `X0` cae y vuelve |
| Emergencia | Activar `Emergencia` | Todas las salidas caen y el ciclo queda bloqueado |

Si `X1`, `X5` o `X7` aparecen en 0 con el modelo en verde, revisar el modo de
direcciones antes de tocar el Ladder: puede ser una entrada `%I` sobrescrita.

## 4. Secuencia de marcha

1. Pulsar `Inicio` (mínimo 250 ms).
2. La máquina entra en **home**: confirma `X0`, `X1` y `X5`.
3. Ejecuta la **purga** de ocho posiciones: evacuación con `Y4`, extracción con `Y1` y
   avance con `Y0`.
4. Al terminar la purga pasa a **espera**.
5. Con botella en `X4` se detiene `Y2`, se inserta con `Y3` y se avanza a llenado.
6. En estación 2, con `X3`, `X7` y estrella alineada, se activan `Y5` y `Y6`.
7. El llenado termina por `X2` o por `T_Llenado`.
8. La botella avanza tres pasos y se extrae con `Y1`; `Y4` la evacúa.
9. La máquina vuelve a espera.

## 5. Durante la prueba

- Mantener la pestaña del modelo en **primer plano**. Si pasa a segundo plano, el
  navegador puede frenar los temporizadores del worker y los movimientos se alargan.
- No abrir TIA ni PLCSIM mientras corre una prueba que se quiera registrar: el cambio de
  foco y el consumo de CPU alteran la medición.
- Registrar la hora, la versión y el estado inicial antes de cada ciclo.
- Ante cualquier movimiento anómalo, usar **Parada**; ante riesgo, **Emergencia**.

## 6. Parada y apagado

1. **Parada:** corta la alimentación y el llenado, deja terminar la maniobra en curso y
   pausa. `Inicio` reanuda.
2. **Emergencia:** corta todas las salidas en el scan que recibe la señal. No se promete
   un corte físico instantáneo con comunicación de por medio.
3. Tras emergencia: reconocer, despejar la máquina y **repetir la purga**. No hay
   rearranque automático.
4. Antes de cerrar: poner la CPU en STOP, detener el proxy, cerrar el navegador y luego
   PLCSIM y TIA.

## 7. Fallas típicas

| Síntoma | Causa probable | Qué revisar |
|---|---|---|
| `Inicio` no mueve nada | Driver S7-PLCSIM desconectado | Estado del driver; `IB0` en la tabla |
| `X1`, `X5` o `X7` en 0 con el modelo correcto | Entradas `%I` sobrescritas | Cambiar a modo M o revisar el driver |
| El proxy responde `503` | Sin lectura buena en 2 s | CPU en RUN; PUT/GET; IP |
| Un tag no aparece | Nombre distinto | Renombrar la escena exactamente como la tabla |
| La estrella avanza de a dos pasos | `X0` tratado como pulso | Usar flanco y esperar `X0 = 0` |
| Un movimiento tarda más de 3 s | Pestaña en segundo plano o carga del equipo | Traer el modelo al frente; repetir |
| La secuencia queda en fallo tras la purga | Timeout de movimiento | Revisar `T_Movimiento` y la traza |
| TIA se cierra sin ventana al relanzar | Cierre anómalo de TIA/PLCSIM | Reabrir manualmente; no automatizar el cierre |

## 8. Límites del procedimiento

- No se probó con hardware real.
- La purga completa de ocho posiciones no está registrada de punta a punta.
- El llenado, la dosificación y la extracción con botellas no aparecen en la traza
  disponible.
- Los tiempos son de diseño; no se midieron con instrumento.
- La puesta en marcha real exige evaluar riesgo, guardas y paro de emergencia
  independientes del PLC.
