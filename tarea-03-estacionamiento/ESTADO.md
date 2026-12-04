# Estado técnico — Tarea 3

Última revisión de esta ficha: 2026-12-04.

## Artefactos y estados

| Artefacto | Versión | Estado | Evidencia | Límite |
|---|---|---|---|---|
| Diseño de control | 18 Networks, 69 tags | DISEÑADO | `docs/DISENO.md`, `ladder/tags.tsv` | Sin prueba funcional |
| Mapa de señales | 31 E/S digitales + 4 DInt | DISEÑADO | `docs/DISENO.md` | Direcciones no verificadas contra una CPU física |
| Bloques de datos | `DB103`, `DB104`, `DB105` | COMPILADO | Registro del 2026-11-05 | Exportados de una copia de trabajo |
| OB1 con 18 Networks | Paquete de importación | COMPILADO | `evidencias/COMPILACION_20261105.md` | La Network 1 llama a `FC9000` de terceros; el OB1 no se publica |
| Simulación en PLCSIM | — | NO EJECUTADO | Sin registro | — |
| Pruebas P01–P16 | — | PENDIENTE | `pruebas/PLAN_PRUEBAS.md` | Ningún caso ejecutado |

## Qué acredita el registro de compilación

- Importación de `Main`, `T3_ContadorDia`, `T3_TPEmitirEntrada` y `T3_TPEmitirSalida`.
- Creación de la tabla con **69 tags**.
- Compilación con **0 errores y 1 advertencia**.
- `Project.Save` confirmado.
- Declaración explícita de que **no se descargó ni se simuló**.

## Qué no acredita

- Que la secuencia funcione.
- Que las direcciones coincidan con una CPU o escena reales.
- Que la polaridad de las barreras sea la correcta en el modelo.
- Que los displays muestren el valor esperado.
- Que las pruebas P01–P16 pasen.

## Advertencia de compilación

> `Inputs or outputs are used that do not exist in the configured hardware.`

La configuración usa una CPU 1211C, que no tiene 20 salidas digitales integradas. El
programa declara 20 salidas Bool y cuatro salidas DInt. La advertencia es esperada y no
impide simular, pero un montaje real requeriría ampliar hardware o remapear señales.

## Integridad de los archivos publicados

| Archivo | SHA-256 |
|---|---|
| `ladder/tags.tsv` | `138EB25B45E2D37C9A2A366C4BB95FBC59C816E2B5856F40CB68E8B9A9880327` |
| `ladder/db/T3_ContadorDia.xml` | `8D30F83D6F4CA3CB92FC91C64D36B96B1E3A0DA713A243A9F21494E9377AB3B7` |
| `ladder/db/T3_TPEmitirEntrada.xml` | `CCAF6EA9C635749BF25DEEB190218A9C65C39B299B1DB9B58C2A666E711F58C1` |
| `ladder/db/T3_TPEmitirSalida.xml` | `3DFA8A212975E435B6644F1B1903E12B2215AD9BAFA9DB063E9E6A284626B0FC` |

Los tres XML son exportaciones V19 con metadatos de creación del 2026-11-05. No
contienen rutas, nombres ni credenciales.

## Reproducibilidad

No es posible recompilar solo con este repositorio:

1. Falta el proyecto base y el bloque `FC9000` que llama la Network 1.
2. El XML completo del OB1 no se publica.
3. Los `DB` exportados necesitan las llamadas del OB1 para tener sentido.

Para reproducir el diseño hay que reconstruir el OB1 a partir de `docs/LADDER.md` en un
proyecto V19 con la CPU y el `FC9000` del curso, y luego ejecutar el plan de pruebas.

## Pendientes

1. Importar en una copia descartable y compilar.
2. Ejecutar P01–P16 en PLCSIM.
3. Verificar polaridad de barreras, tiempos de 6 s y displays en el modelo.
4. Registrar evidencia y actualizar esta ficha.
