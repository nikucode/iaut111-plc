# Secuencia y estados

## 1. Fases

La variante serial usa ocho fases, una activa a la vez:

| Fase | Nombre | Objetivo |
|---|---|---|
| `HM` | Home | Alinear la estrella y confirmar reposo de bielas |
| `PU` | Purga | Vaciar las ocho posiciones antes de producir |
| `ES` | Espera | Esperar botella y armar la admisión |
| `IN` | Ingreso | Insertar una botella en la posición 0 |
| `GL` | Giro a llenado | Avanzar hasta la estación 2 |
| `LL` | Llenado | Dosificar con `Y5` y `Y6` |
| `GS` | Giro a salida | Avanzar tres pasos confirmados |
| `SL` | Salida | Extraer y evacuar por la cinta |

```mermaid
stateDiagram-v2
    [*] --> HM
    HM --> PU: home confirmado
    PU --> ES: 8 posiciones purgadas
    ES --> IN: botella en X4
    IN --> GL: inserción confirmada
    GL --> LL: X3 y estrella alineada
    LL --> GS: X2 o tiempo máximo
    GS --> SL: tres pasos confirmados
    SL --> ES: extracción y evacuación
    HM --> HM: fallo de posición
    PU --> PU: timeout o posición incoherente
```

## 2. Home

Condiciones de salida: `X0 = 1` (estrella alineada), `X1 = 1` y `X5 = 1` (bielas en
reposo). Si `X0 = 0`, se comanda `Y0` con vigilancia de tiempo. Si `X1` o `X5` no están
en reposo, no se mueve la estrella: se reporta fallo.

## 3. Purga

Objetivo: dejar la máquina sin botellas y el contador de posición en cero.

1. `Y2 = 0`, `Y5 = 0`, `Y6 = 0`; `Y4 = 1` para evacuar.
2. En cada parada alineada se pulsa la extracción (`Y1`).
3. Se avanza un paso (`Y0`) y se repite.
4. Se cuentan **ocho posiciones distintas**.
5. Al terminar, con `X3 = 0` y bielas en reposo, la purga se declara completa.

Un timeout no declara la purga terminada. Tras una emergencia se invalida el ciclo y se
exige una nueva purga.

## 4. Ingreso

- La alimentación (`Y2`) se mantiene mientras no haya botella en el tope (`X4 = 0`).
- Con `X4 = 1` se detiene `Y2` y se pulsa la biela de ingreso (`Y3`).
- La inserción se confirma con la salida y el regreso de `X5` (`Fall` + `Rise`).
- Si `X5` no regresa dentro del tiempo de vigilancia, se reporta fallo; el timeout **no**
  cuenta como inserción exitosa.
- La admisión se arma con el flanco de bajada de `X4` para no insertar dos veces.

## 5. Llenado

Habilitación: `X3 = 1` (botella en estación 2), `X7 = 1` (nivel suficiente), `X2 = 0` y
sin emergencia.

Mientras dura: `Y5 = 1` y `Y6 = 1`.

Fin por cualquiera de:

1. `X2 = 1` (botella llena, ~92 %).
2. `T_Llenado` vence (respaldo si `X2` no conmuta).
3. `X3 = 0` (se perdió la botella).
4. `X7 = 0` (nivel bajo).
5. Emergencia.

Si se pierde `X3` o `X7`, el llenado se **suspende**, no se declara terminado. La dosis
queda incompleta y debe diagnosticarse.

## 6. Avance y salida

- Tras el llenado se avanzan **tres pasos confirmados** hasta la estación 5.
- La extracción usa `Y1`; la evacuación usa `Y4`.
- `Y4` se mantiene el tiempo necesario para que la botella abandone la cinta (~4,3 s de
  recorrido); se usa `T_Evac` como respaldo.
- La máquina no admite otra botella hasta cerrar la salida.

## 7. Interlocks

| Regla | Implementación |
|---|---|
| No mover la estrella con bielas extendidas | `Y0` exige `X1` y `X5` en reposo |
| No llenar con la estrella girando | `Y5`/`Y6` exigen `X3` y estrella alineada |
| No alimentar con botella en el tope | `Y2` se corta con `X4` |
| No dosificar sin nivel | `X7 = 0` corta `Y5`/`Y6` |
| No dosificar dos veces la misma botella | Fin por `X2` o tiempo, con marca de fase |
| No arrancar tras emergencia sin purga | La emergencia invalida el ciclo |
| Una bobina por salida | Consolidación final de `Y0`–`Y6` |

## 8. Temporizadores

| Timer | Valor documentado | Función |
|---|---|---|
| `T_Asiento` | 0,25 s | Estabilización tras un movimiento |
| `T_Movimiento` | 3 s | Vigilancia de esperas incoherentes |
| `T_Llenado` | 3,2 s | Respaldo del sensor `X2` |
| `T_Evac` | 4,5 s | Respaldo de la evacuación por cinta |

Los valores son de diseño. `T_Movimiento = 3 s` es mayor que el movimiento real de una
biela (1,5 s); por eso un timeout indica un problema, no una operación normal.

## 9. Parada y emergencia

- **Parada:** cancela nuevas maniobras, corta `Y2` y el llenado (`Y5`/`Y6`); deja
  terminar el movimiento de biela en curso y luego pausa. `Inicio` reanuda.
- **Emergencia:** corta todas las salidas en el scan que recibe la entrada. No se promete
  un tiempo físico instantáneo con comunicación de por medio. Exige reconocimiento y
  nueva purga; no hay rearranque automático.

## 10. Estados residuales

- Contadores y marcas de fase no son retentivos al arranque.
- La purga reconstruye la posición; sin purga no se declara la máquina lista.
- Una parada a mitad de dosis deja una botella parcial: el diagnóstico debe detectarlo.
- Un movimiento cortado por emergencia puede dejar una biela fuera de reposo; el home lo
  detecta antes de mover la estrella.
