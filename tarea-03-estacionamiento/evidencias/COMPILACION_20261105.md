# Evidencia de compilación — 2026-11-05

Extracto **anonimizado y fiel** del registro generado por la herramienta de importación
y compilación. Se eliminaron rutas absolutas y el nombre del proyecto base; no se alteró
ningún resultado.

## Identificación

| Dato | Valor |
|---|---|
| Registro | `operacion.log`, 9.137 bytes |
| SHA-256 del registro | `3D0BE5E189A0C24C562992FE298BF6A13197A052AACAD6A903CA2F7EA42FFC2F` |
| Paquete importado | `Main.xml`, 130.543 bytes, SHA-256 `E972AC926B5423AF80F27BFD20D351721285A5D7D9FA3CA60AD30B4FB4499E7C` |
| Reexportación posterior | `Main-despues.xml`, 100.513 bytes, SHA-256 `EB297AF913795A487D88339EDA2D21BA737B41A4785C46EC8B40CD7885FE300A` |
| Herramienta | Openness V19 sobre una copia descartable del proyecto base del curso |
| Fecha | 2026-11-05, sesión `201557` |

## Extracto

```text
Proyecto verificado: [ruta omitida]/[proyecto base del curso].ap19
Modo: APLICAR, COMPILAR y GUARDAR si no hay errores
Main.IsConsistent=True; CodeModifiedDate=05-11-2026 20:36:59; CompileDate=05-11-2026 20:41:59
Alias obsoletos respaldados y sin referencias en bloques preservados: 18. Se retirarán solo al aplicar; no en verificar.
Precondiciones y XSD de FlgNet correctos. FC9000 y primera Network preservados.
...
OK tabla y 69 tags creados dentro de transacción
INICIO importar T3_ContadorDia
OK importado T3_ContadorDia dentro de transacción
INICIO importar T3_TPEmitirEntrada
OK importado T3_TPEmitirEntrada dentro de transacción
INICIO importar T3_TPEmitirSalida
OK importado T3_TPEmitirSalida dentro de transacción
INICIO sustituir Main por API dentro de transacción
OK importación de Main retornó
OK transacción de importación finalizada; cambios en sesión, aún no guardados por esta herramienta
Compilación TIA: Warning; errores=0; advertencias=1
Warning | PLC_1 |
Success | Program blocks |
Success | Main (OB1) | Block was successfully compiled.
Success | T3_ContadorDia (DB103) | Block was successfully compiled.
Success | T3_TPEmitirEntrada (DB104) | Block was successfully compiled.
Success | T3_TPEmitirSalida (DB105) | Block was successfully compiled.
Warning | General warnings |
Warning |  | Inputs or outputs are used that do not exist in the configured hardware.
Warning |  | Compiling finished (errors: 0; warnings: 1)
...
INICIO Project.Save; hasta aquí no se ha solicitado guardado
OK Project.Save retornó. APLICADO, COMPILADO SIN ERRORES Y GUARDADO. No descargado ni simulado.
```

## Hechos acreditados

1. Se importaron `Main` y los tres bloques `DB103`–`DB105`.
2. Se creó la tabla con **69 tags**.
3. La compilación terminó con **0 errores y 1 advertencia**.
4. `Project.Save` se ejecutó y retornó correctamente.
5. La Network 1 y el bloque `FC9000` se preservaron.
6. El propio registro declara que **no hubo descarga ni simulación**.

## La advertencia

> `Inputs or outputs are used that do not exist in the configured hardware.`

El programa declara 20 salidas Bool y cuatro salidas `DInt`, pero la CPU configurada
(1211C) no tiene esa cantidad de salidas integradas. TIA compila igual; la advertencia
se refiere al hardware, no a la lógica.

## Qué no demuestra

- No demuestra que la secuencia funcione.
- No demuestra que las barreras abran en el sentido correcto.
- No demuestra los tiempos de 6 s ni los displays.
- No sustituye las pruebas P01–P16.
- No es una reproducción actual: es un registro histórico del 2026-11-05.

## Nota sobre la versión

Los XML exportados declaran `Engineering version="V19"`. El registro no imprime la
versión de TIA; se infiere V19 por los artefactos y por la API usada. El proyecto base
pertenece al curso y no se distribuye.

## Otros artefactos del mismo paquete

Los tres bloques de datos publicados en [`../ladder/db/`](../ladder/db/) fueron
importados y compilados en esta misma sesión. Sus hashes están en
[`../ESTADO.md`](../ESTADO.md).
