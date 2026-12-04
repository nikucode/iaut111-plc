# Diseño de control — Estacionamiento

## 1. Requisitos funcionales

Redactados a partir del enunciado del curso, sin reproducir su texto.

| ID | Requisito |
|---|---|
| RF-01 | El sistema admite hasta 16 vehículos simultáneos. |
| RF-02 | Un ingreso solo se acepta con ocupación menor que 16 y sin otro tránsito pendiente. |
| RF-03 | Una salida solo se acepta con ocupación mayor que 0. |
| RF-04 | Cada ingreso aceptado suma 1 a la ocupación, 1 a los ingresos del día y 700 a la ganancia. |
| RF-05 | Cada salida aceptada resta 1 a la ocupación; no altera ingresos ni ganancia. |
| RF-06 | La barrera del carril involucrado se abre durante 6 s. |
| RF-07 | Entrada y salida simultáneas: la salida se ejecuta y la entrada espera un ciclo; nunca se cuentan ambas a la vez. |
| RF-08 | Los sensores de confirmación liberan el tránsito, pero no vuelven a contar el vehículo. |
| RF-09 | Los displays muestran ocupación, cupos, ingresos y ganancia como enteros de 32 bits. |
| RF-10 | Existen dos reinicios independientes: ingresos diarios y ganancia. Ninguno modifica la ocupación. |
| RF-11 | Con 16 vehículos se enciende el piloto de lleno; con 0, el de vacío; entre 1 y 15, el de disponible. |
| RF-12 | Los botones de parada de cinta detienen solo su carril y no son un paro general. |

## 2. Capacidad y aritmética

- Ocupación: `0..16`.
- Cupos: `16 − ocupación`.
- Ingresos: contador incremental del día.
- Ganancia: `700 × ingresos aceptados`.
- Estados calculados, no enclavados: `EsLleno = ocupación ≥ 16`, `EsVacio = ocupación ≤ 0`.

Una llegada rechazada por lleno, vacío o barrera ocupada **no se encola**. El evento se
descarta y se requiere una nueva llegada.

## 3. Arquitectura

Lógica dirigida por eventos, sin una máquina de estados explícita:

1. **Captura:** se detectan flancos de botones y sensores; cada señal tiene su propia
   memoria de flanco.
2. **Validación:** la solicitud se acepta solo si hay límite disponible y no hay tránsito.
3. **Arbitraje:** la salida tiene prioridad absoluta; la entrada válida simultánea queda
   pendiente un ciclo.
4. **Conteo:** un `CTUD` mantiene la ocupación; un `CTU` cuenta ingresos; una `ADD`
   acumula la ganancia solo con ingreso aceptado.
5. **Actuación:** dos `TP` de 6 s abren las barreras; los emisores usan pulsos de 200 ms.
6. **Confirmación:** el sensor posterior libera el tránsito y no vuelve a contar.

```mermaid
flowchart TD
    subgraph Captura
        F1[Flancos de botones]
        F2[Flancos de sensores]
    end
    subgraph Decisión
        S1[Solicitud de entrada]
        S2[Solicitud de salida]
        P[Prioridad de salida]
    end
    subgraph Conteo
        C1[CTUD ocupación 0..16]
        C2[CTU ingresos]
        C3[ADD ganancia]
    end
    subgraph Salidas
        B1[TP barrera entrada 6 s]
        B2[TP barrera salida 6 s]
        L[Pilotos y displays]
    end
    F1 --> S1
    F1 --> S2
    F2 --> S1
    F2 --> S2
    S1 --> P
    S2 --> P
    P --> C1
    P --> C2
    P --> C3
    C1 --> L
    C2 --> L
    C3 --> L
    S1 --> B1
    S2 --> B2
```

## 4. Mapa de señales

### Entradas digitales (11)

| Dirección | Símbolo | Función |
|---|---|---|
| `%I0.0` | `T3_GenerarEntrada` | Botón de entrada; también rearma la marcha del carril |
| `%I0.1` | `T3_GenerarSalida` | Botón de salida; también rearma la marcha del carril |
| `%I0.2` | `T3_PreEntrada` | Sensor previo de entrada |
| `%I0.3` | `T3_PreSalida` | Sensor previo de salida |
| `%I0.4` | `T3_PararCIN1` | Detiene las cintas de entrada |
| `%I0.5` | `T3_PararCIN2` | Detiene las cintas de salida |
| `%I0.6` | `T3_ResetIngresos` | Reinicia ingresos del día |
| `%I0.7` | `T3_ResetGanancia` | Reinicia ganancia del día |
| `%I1.0` | `T3_DiaMenos` | Botón `DIA−`; su luz asociada está en `%Q1.7` |
| `%I1.1` | `T3_ConfirmEntrada` | Sensor de confirmación de entrada |
| `%I1.2` | `T3_ConfirmSalida` | Sensor de confirmación de salida |

`%I1.3`–`%I1.7` quedan libres.

### Salidas digitales (20)

| Dirección | Símbolo | Función |
|---|---|---|
| `%Q0.0` | `T3_LuzEntrada` | Luz del botón de entrada |
| `%Q0.1` | `T3_LuzSalida` | Luz del botón de salida |
| `%Q0.2` | `T3_CintaEntrada1` | Cinta de entrada |
| `%Q0.3` | `T3_CintaEntrada2` | Cinta de entrada auxiliar |
| `%Q0.4` | `T3_CintaSalida1` | Cinta de salida |
| `%Q0.5` | `T3_CintaSalida2` | Cinta de salida auxiliar |
| `%Q0.6` | `T3_BarreraEntrada` | Barrera de entrada |
| `%Q0.7` | `T3_BarreraSalida` | Barrera de salida |
| `%Q1.0` | `T3_Vacio` | Piloto verde: sin vehículos |
| `%Q1.1` | `T3_Disponible` | Piloto amarillo: hay cupo |
| `%Q1.2` | `T3_Lleno` | Piloto rojo: 16 vehículos |
| `%Q1.3` | `T3_LuzPararCIN1` | Luz del botón de parada de entrada |
| `%Q1.4` | `T3_LuzPararCIN2` | Luz del botón de parada de salida |
| `%Q1.5` | `T3_LuzResetIngresos` | Luz del reinicio de ingresos |
| `%Q1.6` | `T3_LuzResetGanancia` | Luz del reinicio de ganancia |
| `%Q1.7` | `T3_LuzDiaMenos` | Luz de `DIA−` |
| `%Q2.0` | `T3_EmisorEntrada` | Emisor de objetos de entrada |
| `%Q2.1` | `T3_EmisorSalida` | Emisor de objetos de salida |
| `%Q2.2` | `T3_RemovedorEntrada` | Removedor de entrada |
| `%Q2.3` | `T3_RemovedorSalida` | Removedor de salida |

### Displays numéricos (4)

| Dirección | Símbolo | Contenido |
|---|---|---|
| `%QD38` | `T3_DisplayGanancia` | Ganancia del día |
| `%QD46` | `T3_DisplayOcupacion` | Vehículos dentro |
| `%QD50` | `T3_DisplayIngresos` | Ingresos del día |
| `%QD54` | `T3_DisplayCupos` | Cupos disponibles |

Los canales numéricos del modelo son de 32 bits; en TIA se declaran `DInt`.

## 5. Memoria interna

| Rango | Uso |
|---|---|
| `%M200.0`–`%M203.5` | Marcha, flancos, solicitudes, eventos, temporizadores y estados |
| `%MD220` | Ocupación (`DInt`) |
| `%MD224` | Ingresos del día (`DInt`) |
| `%MD228` | Ganancia del día (`DInt`) |
| `%MD232` | Cupos (`DInt`) |
| `DB103` | `IEC_DCOUNTER` para el `CTU` de ingresos |
| `DB104` | `IEC_TIMER` del pulso del emisor de entrada |
| `DB105` | `IEC_TIMER` del pulso del emisor de salida |

La ocupación se mantiene en el `CTUD` original (`DB7`) y se copia a `MD220` para las
comparaciones y los displays. Los reinicios diarios no tocan el `CTUD`.

## 6. Decisiones y justificación

| Decisión | Motivo |
|---|---|
| Contar en la admisión, no en la confirmación | La confirmación es posterior y puede perderse; contar dos veces es peor que no contar |
| Salida prioritaria | Evita bloquear la salida con una entrada simultánea y mantiene la ocupación bajo control |
| Entrada pendiente un ciclo | No se pierde el evento ni se cuentan ambos en el mismo scan |
| `CTUD` con `R` y `LD` en falso | Los reinicios diarios no deben alterar la ocupación |
| Un solo `TP` por barrera | Garantiza un pulso acotado y evita bobinas duplicadas |
| Polaridad `Q=1` en reposo, `Q=0` abriendo | Se infirió del programa base; debe comprobarse visualmente |
| Estados calculados, no enclavados | Evita marcas inconsistentes tras un reinicio |

## 7. Límites del diseño

- La polaridad mecánica de las barreras no se verificó en el modelo.
- Los tiempos de 6 s y 200 ms son nominales, no medidos.
- No hay sensor de presencia absoluta por cupo; la ocupación es un contador.
- Una pérdida de vehículo sin confirmación desincroniza el contador.
- El diseño no cubre fallas de comunicación ni reinicio en caliente.
