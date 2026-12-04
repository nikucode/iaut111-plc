# El Ladder de Tarea 3

El programa se organiza en **18 Networks** dentro de `Main [OB1]`. La versión anterior
tenía 62 Networks; esta reorganización agrupa ramas por función sin cambiar la lógica.

> **Alcance:** aquí se explica el Ladder, pero no se publica el XML del OB1. La Network 1
> contiene una llamada a un bloque de terceros (`FC9000`), y un XML parcial no sería un
> programa importable. El diseño completo está en [`DISENO.md`](DISENO.md).

## Las 18 Networks

| N.º | Nombre | Función |
|---|---|---|
| 1 | Llamada a `FC9000` | Bloque de comunicación del curso; se conserva literalmente. **No es código propio.** |
| 2 | Ocupación previa y límites | Copia el valor del `CTUD` a `Ocupacion` y calcula lleno/vacío. |
| 3 | Flancos de botones y sensores | Un pulso por transición 0→1, con memoria independiente por señal. |
| 4 | Marcha y parada por carril | Enclava la marcha de cada cinta; la parada tiene prioridad. |
| 5 | Solicitudes válidas | Captura una llegada nueva solo si el límite y el tránsito lo permiten. |
| 6 | Autorizar salida | La salida es prioritaria y dura un ciclo. |
| 7 | Autorizar entrada | Si hay salida simultánea, la entrada espera un ciclo. |
| 8 | `CTUD`, `CTU` y cobro diario | Ocupación 0..16, ingresos del día y suma de 700 por ingreso aceptado. |
| 9 | Consumir solicitudes y `TP` de barreras | Borra la solicitud después de usarla y temporiza la apertura. |
| 10 | Confirmaciones y tránsito | Libera el tránsito cuando llega el sensor posterior. |
| 11 | Cupos y estados actualizados | `16 − ocupación` y estados de lleno/vacío/disponible. |
| 12 | Pilotos de ocupación | Enciende verde, amarillo o rojo de forma mutuamente excluyente. |
| 13 | Salidas de barreras | Una sola bobina por barrera, con la polaridad definida. |
| 14 | Cintas por carril | Cada cinta responde solo a su marcha y a su parada. |
| 15 | Pedidos de emisión | Un pedido por pulsación, con cupo y sin tránsito pendiente. |
| 16 | Reserva y pulsos de emisión | Enclava el tránsito desde el pedido hasta la confirmación. |
| 17 | Removedores y luces de panel | Habilita removedores en RUN y gobierna las luces de botones. |
| 18 | Cuatro displays `DInt` | Copia ocupación, cupos, ingresos y ganancia a los canales numéricos. |

## Reglas de diseño

1. **Una bobina por actuador.** Cada salida `Q` se escribe en una sola Network. Las
   ramas internas solo activan marcas de petición.
2. **Eventos, no niveles.** Los botones y sensores se usan por flanco. Un sensor que
   permanece en 1 no genera conteos repetidos.
3. **Un solo contador de ocupación.** El `CTUD` es la fuente de verdad; `MD220` es una
   copia para comparar y mostrar.
4. **Rechazo sin cola.** Una llegada inválida se descarta; no se acumula para el futuro.
5. **Prioridad de salida.** El arbitraje se resuelve antes de tocar los contadores.
6. **Reinicios aislados.** `ResetIngresos` y `ResetGanancia` no comparten bobina con el
   `CTUD`.
7. **Borrar la solicitud al consumirla.** Evita que un evento se procese dos veces.

## Flujo de un ingreso

```mermaid
sequenceDiagram
    participant B as Botón/Portal
    participant P as Programa
    participant C as CTUD
    participant Q as Barrera
    B->>P: Flanco de entrada
    P->>P: ¿Ocupación < 16 y sin tránsito?
    alt Válido
        P->>C: CU + 1
        P->>Q: TP 6 s
        P->>P: Marca tránsito
        B->>P: Sensor de confirmación
        P->>P: Libera tránsito
    else Inválido
        P->>P: Descarta el evento
    end
```

## Temporizadores y contadores

| Elemento | Valor | Uso |
|---|---|---|
| `TP` de barrera | 6 s | Apertura acotada por carril |
| `TP` de emisor | 200 ms | Un objeto por pulsación |
| `CTUD` | 0..16 | Ocupación |
| `CTU` | — | Ingresos del día |
| `ADD` | 700 | Ganancia por ingreso |

Los `TP` usan bloques de datos de instancia independientes (`DB104`, `DB105` para los
emisores; `DB3` y `DB5` para las barreras). El `CTU` usa `DB103`.

## Cómo revisar el Ladder sin TIA

1. Identifica la Network por su título en la tabla anterior.
2. Sigue la alimentación hasta la bobina: cada rama tiene una condición de habilitación.
3. Verifica que la marca de solicitud se borre después de consumirse.
4. Comprueba que ninguna `Q` tenga dos bobinas.
5. Contrasta el comportamiento esperado con [`../pruebas/PLAN_PRUEBAS.md`](../pruebas/PLAN_PRUEBAS.md).
