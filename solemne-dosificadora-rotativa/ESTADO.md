# Estado técnico — Dosificadora rotativa

Última revisión de esta ficha: 2026-12-04.

## Versión de referencia

| Dato | Valor |
|---|---|
| Carpeta entregada | `Recuperado_Solemne_3` (83 archivos, 1,8 MB) |
| Proyecto | `Programa_Base_Sin Logica.ap19`, 151.384 bytes |
| SHA-256 del `.ap19` | `68F243ACC8D3EC55787EB3035F90E31FE98E22069EAC739B4BE1FE902AE21C04` |
| SHA-256 de `System/PEData.plf` | `8697BFCF5071AF2FD2320B55E68531DC88E9C191FFBA22FB9D0380C95DB4D481` |
| Coincidencia | Idénticos a `Entrega_Serial_Original`, descargada a PLCSIM el 2026-12-03 |
| Contenido | Variante **serial**, 31 Networks (documentada; no reexportada) |

El binario del proyecto contiene datos del equipo donde se guardó. Por eso **no se
publica**; solo se documenta.

## Artefactos y estados

| Artefacto | Versión | Estado | Evidencia | Límite |
|---|---|---|---|---|
| Arquitectura y secuencia | Serial, 8 fases | DISEÑADO | `docs/ARQUITECTURA.md`, `docs/SECUENCIA_Y_ESTADOS.md` | Propuesta documentada |
| Ladder serial | 31 Networks, 155 rungs | COMPILADO | Compilación del 2026-11-29: 0 errores, 1 advertencia; `Project.Save` confirmado | Registro histórico, no reproducido hoy |
| Binario entregado | `Recuperado_Solemne_3` | NO VERIFICADO (contenido) | SHA-256 idéntico a la copia descargada el 2026-12-03 | No se reexportó su lógica |
| Vínculo compilación ↔ binario | — | NO ACREDITADO DIRECTAMENTE | Identidad de hashes y bitácora; sin reexportación | No se puede afirmar que el binario contenga exactamente ese Ladder |
| Simulación en PLCSIM | 3 extracciones de purga | SIMULADO PARCIAL | Traza del 2026-12-03 | 2 completas y 1 con timeout; sin botellas |
| Integración con modelo 3D | Factory I/O / proxy | SIMULADO PARCIAL | Misma traza | Sin prueba sostenida |
| Validación funcional | — | NO ACREDITADA | — | No hay campaña completa |
| Networks finales | PDF de 10 páginas | INSPECCIONADO | Networks 1–31 visibles; catálogo en `docs/NETWORKS_SERIAL.md` | Corresponde a `Programa_Base_Sin Logica`; no prueba identidad con el binario entregado |
| Escena puente | 11 entradas / 7 salidas | INSPECCIONADA | `escena/puente-io.factoryio` | Panel de señales; no contiene la mecánica 3D |

## Qué acredita la evidencia

1. La variante serial compiló con **0 errores** y **1 advertencia** de E/S.
2. El proyecto se guardó (`Project.Save` confirmado por API).
3. El 2026-12-03 se descargó a PLCSIM V19 y la CPU quedó en RUN.
4. En la traza, las dos primeras extracciones de purga completaron: `Y1` duró 1,50 s y
   1,56 s; `X1` regresó a los 1,44 s y 1,41 s desde la orden.
5. La tercera extracción terminó con timeout: `Y1` duró 4,42 s y `X1` regresó 136 ms
   después del corte; la secuencia se detuvo.
6. La traza no contiene botellas ni llenado: `X2`, `X3` y `X4` permanecieron en 0 y
   `Y5`/`Y6` no se activaron.

## Qué no acredita

- Que la secuencia completa funcione de forma sostenida.
- Que la purga de ocho posiciones sea correcta en todos los casos.
- Que el fallo de la tercera extracción se deba únicamente a la pestaña del navegador en
  segundo plano. Es la hipótesis principal, **no una causa demostrada de forma aislada**.
- Que el binario entregado tenga exactamente 31 Networks: no se reexportó.
- Que el PDF de Networks corresponda a `Recuperado_Solemne_3`: su portada identifica
  `Programa_Base_Sin Logica`, pero no demuestra identidad con el binario entregado.
- Que la dosificación mantenga el volumen dentro de tolerancia.

## Advertencia de compilación

> `Inputs or outputs are used that do not exist in the configured hardware.`

Es la misma advertencia esperada en los tres trabajos: el mapa oficial usa más E/S que
las integradas en la CPU configurada. TIA compila; el aviso es de hardware.

## Límites de publicación

- No se publica el `.ap19`, `PEData.plf`, `Vci`, `XRef` ni respaldos.
- No se publican `FC9000`, el modelo 3D ni el `proxy_s7.js` del curso.
- No se publica el video ni el PDF de Networks.
- No se publican rutas, usuarios ni direcciones de infraestructura privada.

## Pendientes

1. Reexportar la lógica del binario entregado para confirmar Networks y tags.
2. Repetir la simulación con la pestaña en primer plano y registrar más ciclos.
3. Ejecutar la purga completa y verificar las ocho posiciones.
4. Medir volumen y tiempos con instrumento.
5. Probar parada, emergencia y nivel bajo en cada fase.
