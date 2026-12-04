# Arquitectura de la dosificadora

## 1. Capas del sistema

| Capa | Componente | Función |
|---|---|---|
| Control | S7-1200 + TIA Portal V19 | Lógica Ladder, interlocks, temporizadores |
| Simulación | S7-PLCSIM V19 | CPU virtual |
| Puente de referencia | Factory I/O + Web API (`:7410`) | Escena puente de 11 sensores y 7 actuadores |
| Puente directo | NetToPLCSim + `proxy_s7.js` | S7 por puerto 102, sin Factory I/O |
| Proxy | Node.js | Sirve el HTML y expone `/api` en `:8080` |
| Modelo | HTML/JavaScript | Estrella, bielas, cintas, estanque y botellas |

```mermaid
flowchart LR
    subgraph A["Cadena de referencia"]
        P1["S7-PLCSIM"] <-->|"driver S7"| F["Factory I/O + Web API :7410"]
        F <-->|"HTTP /api"| X1["proxy.js :8080"]
    end
    subgraph B["Cadena directa"]
        P2["S7-PLCSIM"] <-->|"S7 :102"| N["NetToPLCSim"]
        N <-->|"NodeS7"| X2["proxy_s7.js :8080"]
    end
    X1 <--> H["modelo HTML en el navegador"]
    X2 <--> H
```

Las dos cadenas usan la misma tabla de 18 señales y el mismo contrato `/api`. La
primera es la del material del curso; la segunda se agregó para no depender de la Web
API de Factory I/O.

## 2. Estructura del proyecto TIA

- Un único PLC software (`PLC_1`), CPU `6ES7 211-1AE40-0XB0` V4.1, rack 0, slot 1.
- `Main [OB1]` en LAD.
- Network 1: llamada a `FC9000 MHJ-PLC-Lab-Function-S71200`. Es un bloque del curso,
  **no propio**, y no se publica. Se conserva intacta.
- Redes siguientes: lógica propia de la dosificadora.
- 18 tags oficiales (`X0–X7`, `Inicio`, `Parada`, `Emergencia`, `Y0–Y6`), todos Bool.
- Tabla P0_IQ de vigilancia, creada para las pruebas de comunicación.
- Cinco bloques de datos: un `CTU` de posición y cuatro `TON`
  (`T_Asiento`, `T_Movimiento`, `T_Llenado`, `T_Evac`).

La variante serial documentada tiene **31 Networks y 155 rungs**. La cifra proviene de
la generación y compilación de esa variante; no se reexportó el binario entregado.

## 3. Modelo de salidas

Regla central: **una sola bobina por actuador**.

- Las fases y ramas solo activan marcas de petición.
- Un bloque final de salidas concentra la escritura de `Y0`–`Y6`.
- La emergencia domina sobre cualquier petición.
- La estrella (`Y0`) solo se activa con bielas en reposo y sin dosificación.
- El llenado exige `Y5` y `Y6` simultáneos; ninguno solo produce caudal.

```mermaid
flowchart TD
    F[Fases y sensores] --> P[Peticiones internas]
    P --> C[Consolidación de salidas]
    E[Emergencia] --> C
    C --> Y0[Y0 estrella]
    C --> Y1[Y1 biela salida]
    C --> Y2[Y2 cinta entrada]
    C --> Y3[Y3 biela ingreso]
    C --> Y4[Y4 cinta salida]
    C --> Y5[Y5 bomba]
    C --> Y6[Y6 válvula]
```

## 4. Flujo de señales

| Sentido | Medio | Contenido |
|---|---|---|
| Modelo → PLC | Web API o `IB0`, `IB1` | `X0–X7`, `Inicio`, `Parada`, `Emergencia` |
| PLC → modelo | Web API o `QB0` | `Y0–Y6` |

El puente directo transfiere bytes; el de Factory I/O transfiere tags por nombre. En
ningún caso hay DB compartida ni heartbeat. El PLC es dueño de las salidas; el modelo es
dueño de las entradas.

## 5. Restricciones que el PLC debe imponer

El modelo 3D **no** protege la máquina:

- permite mover la estrella con bielas extendidas;
- permite llenar mientras gira (solo pausa el caudal);
- no inhibe la bomba por nivel bajo;
- no detecta atascos, botellas caídas ni pérdida de comunicación.

Por eso los interlocks viven en el Ladder: exclusión estrella/bielas, exclusión
estrella/llenado, corte por `X7`, vigilancia de reposos y timeout de movimientos.

## 6. Modos IQ y M

El modelo ofrece dos mapas:

- **IQ:** `%I0.0–%I1.3` y `%Q0.0–%Q0.6`.
- **M:** `%M100`, `%M101`, `%M110`.

La entrega usa **IQ**. El modo M existe para evitar que PLCSIM sobrescriba `%I` cuando
se fuerza una entrada desde TIA. No se migra a M salvo que `X1`, `X5` o `X7` aparezcan
en falso con el modelo en verde.

## 7. Decisiones de arquitectura

| Decisión | Motivo |
|---|---|
| Secuencia serial de una botella | Cumple el proceso y evita pérdidas por registro de ocupación inválido |
| Purga obligatoria de 8 posiciones | La guía exige evacuar antes de producir |
| Tres pasos confirmados tras llenar | La salida está tres posiciones después de la dosificación |
| `Y4` temporizada tras la extracción | La botella tarda ~4,3 s en abandonar la cinta |
| Flancos con memoria propia | Los sensores son niveles, no pulsos |
| `T_Movimiento` de 3 s | Vigila esperas incoherentes; no declara éxito por timeout |

## 8. Variantes no entregadas

- **Concurrente:** estaciones 0, 2 y 5 en paralelo con la estrella detenida. Se implementó
  y se probó offline, pero un análisis posterior detectó pérdida de dosis ante paradas y
  se bloqueó su uso.
- **Compacta:** 12 Networks con contador de purga. Solo validación offline.
- **Robusta:** watchdog ampliado y `TONR`. Candidato alternativo; tampoco fue la versión
  entregada.

Ninguna de estas variantes es la solución entregada.
