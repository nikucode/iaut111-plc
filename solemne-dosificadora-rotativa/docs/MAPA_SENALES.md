# Mapa de señales de la dosificadora

## 1. Mapa oficial

18 señales Bool: 11 entradas y 7 salidas. Los nombres son los del modelo y los del
programa; no se renombran.

| Señal | Dirección IQ | Dirección M | Tipo | Función |
|---|---|---|---|---|
| `X0` | `%I0.0` | `%M100.0` | Bool | Posición de la estrella (inductivo) |
| `X1` | `%I0.1` | `%M100.1` | Bool | Biela de salida en reposo |
| `X2` | `%I0.2` | `%M100.2` | Bool | Botella llena (capacitivo) |
| `X3` | `%I0.3` | `%M100.3` | Bool | Botella en zona de llenado |
| `X4` | `%I0.4` | `%M100.4` | Bool | Botella en la entrada |
| `X5` | `%I0.5` | `%M100.5` | Bool | Biela de ingreso en reposo |
| `X6` | `%I0.6` | `%M100.6` | Bool | Nivel máximo del estanque |
| `X7` | `%I0.7` | `%M100.7` | Bool | Nivel mínimo del estanque |
| `Inicio` | `%I1.1` | `%M101.1` | Bool | Pulsador NA momentáneo |
| `Parada` | `%I1.2` | `%M101.2` | Bool | Pulsador NA momentáneo |
| `Emergencia` | `%I1.3` | `%M101.3` | Bool | Conmutada; `1` = activa |
| `Y0` | `%Q0.0` | `%M110.0` | Bool | Motor de la estrella |
| `Y1` | `%Q0.1` | `%M110.1` | Bool | Motor de la biela de salida |
| `Y2` | `%Q0.2` | `%M110.2` | Bool | Cinta de entrada |
| `Y3` | `%Q0.3` | `%M110.3` | Bool | Motor de la biela de ingreso |
| `Y4` | `%Q0.4` | `%M110.4` | Bool | Cinta de salida |
| `Y5` | `%Q0.5` | `%M110.5` | Bool | Bomba |
| `Y6` | `%Q0.6` | `%M110.6` | Bool | Electroválvula |

La entrega usa el mapa **IQ**. El mapa **M** existe para evitar que el hardware o
PLCSIM sobrescriba `%I` cuando se fuerza una entrada desde TIA.

> **Atención al reutilizar la escena original:** el `LEEME` del modelo lista
> `Inicio/Parada/Emergencia` en `%I1.0–%I1.2`. El mapa consolidado del proyecto y el
> proxy directo usan `%I1.1–%I1.3`. Antes de conectar hay que hacer coincidir el driver
> con el mapa del programa; si no, `Inicio` no arranca nada.

## 2. Polaridad

Todas las E/S son activas en `1`. No hay lógica negada en el modelo.

| Señal | Comportamiento real |
|---|---|
| `X0` | Es un **nivel**, no un pulso: vale 1 mientras la estrella está dentro de la ventana de alineación (≈38 % del paso). El flanco de subida ocurre al llegar; hay que esperar `X0 = 0` antes de aceptar el siguiente. |
| `X1`, `X5` | Valen 1 en reposo y cerca del final de la vuelta; valen 0 a mitad de carrera. No son finales de carrera exclusivos. |
| `X2` | Pasa a 1 con el llenado ≥ 92 % y permanece en 1. Sin corte, el llenado puede seguir hasta 108 %. |
| `X3` | Solo con botella en el bolsillo de llenado y estrella alineada. |
| `X4` | Botella de cabecera en el tope de la cinta. |
| `X6` | Estanque ≥ 82 %. |
| `X7` | Estanque ≥ 18 %. **`1` significa nivel suficiente**; no es una alarma de nivel bajo. |
| `Inicio`, `Parada` | NA momentáneos; la página garantiza 250 ms mínimos por pulsación. |
| `Emergencia` | Conmutada y retenida; `1` = activa. |

## 3. Consecuencias para el Ladder

1. **Flancos, no niveles.** Un sensor que permanece en 1 no debe generar órdenes
   repetidas. Cada señal crítica necesita su propia memoria de flanco.
2. **Esperar la salida del sensor.** `X0`, `X1` y `X5` pueden quedarse en 1; antes de
   aceptar un nuevo evento hay que verlos caer y volver a subir.
3. **No confiar en `X7` como alarma.** El programa debe cortar `Y5`/`Y6` cuando `X7 = 0`.
4. **`X2` no es un pulso de dosificación.** Es un nivel que confirma el 92 %; el fin de
   llenado necesita además un tiempo máximo de respaldo.
5. **La emergencia domina.** Ninguna fase puede reactivar una salida mientras
   `Emergencia = 1`.

## 4. Direcciones internas

El programa usa marcas `%M` para fases, flancos y peticiones. No forman parte del mapa
oficial y no se publican como interfaz: son detalle de implementación. Las únicas
direcciones que el modelo y el PLC comparten son las 18 de la tabla.

## 5. Qué no se puede forzar en el modelo

El modelo permite simular fallas de `X2`, nivel bajo y huecos de botellas. **No** simula
fallo de `X0`, `X1`, `X3`, `X4` o `X5`, atasco, botella caída, pérdida de comunicación ni
emergencia real. Esas pruebas quedan pendientes y deben hacerse sobre hardware o con un
modelo instrumentado.
