# Comunicación y modelo 3D

## 1. Cadena de referencia

El curso entrega una cadena con **Factory I/O** como puente entre PLCSIM y el modelo
HTML:

```text
TIA Portal V19 → S7-PLCSIM
        ↕  driver Siemens S7-PLCSIM
Factory I/O (escena puente + Web API en :7410)
        ↕  HTTP /api
proxy.js (:8080)
        ↕  HTTP
dosificadora_3d_tia.html (navegador)
```

Factory I/O no dibuja la dosificadora: actúa de **intermediario de E/S**. La escena
puente contiene 11 sensores y 7 actuadores digitales renombrados `X0…X7`, `Inicio`,
`Parada`, `Emergencia`, `Y0…Y6`. El modelo HTML pone la mecánica y la estética.

### Cadena alternativa sin Factory I/O

Para no depender de la Web API se agregó `proxy_s7.js`, que habla S7 directo con
PLCSIM a través de **NetToPLCSim**:

```text
TIA Portal V19 → S7-PLCSIM → NetToPLCSim:102
        ↕  S7 (NodeS7)
proxy_s7.js (:8080)
        ↕  HTTP
dosificadora_3d_tia.html
```

Ambas variantes exponen la misma tabla de 18 señales y el mismo contrato `/api`.
El registro histórico del 2026-12-03 no indica cuál de los dos puentes estaba activo;
la bitácora menciona Factory I/O y `proxy.js` en ejecución. Por eso no se atribuye la
traza a una cadena concreta.

## 2. Preparación de Factory I/O

1. Abrir la escena puente con 11 sensores y 7 actuadores.
2. Renombrar cada tag con el nombre exacto de la tabla de señales.
3. `File → Drivers → Siemens S7-PLCSIM` y asignar cada tag a su dirección.
4. Poner la escena en **Play**.
5. En la consola de Factory I/O ejecutar `app.web_server = True`.

El driver debe apuntar a la CPU correcta (rack 0, slot 1). Si la escena no está en
Play, la Web API responde pero los tags no cambian.

## 3. Proxy

| Dato | `proxy.js` (Factory I/O) | `proxy_s7.js` (directo) |
|---|---|---|
| Destino | `127.0.0.1:7410` | IP del PLC, puerto 102 |
| Dependencia | Factory I/O Ultimate | NodeS7 + NetToPLCSim |
| Puerto local | 8080 | 8080 |
| Modo | Web API | `IQ` o `M` por argumento |

Contrato común:

| Ruta | Uso |
|---|---|
| `GET /api/info` | Modo, IP, rack, slot, área |
| `GET /api/tags` | Estado de las 18 señales; responde `503` si la última lectura buena tiene más de 2 s |
| `PUT /api/tag/values-force/by-name` | Fuerza entradas desde la página |
| `PUT /api/tag/values-release/by-name` | Libera las entradas forzadas |

El proxy directo lee cada **15 ms**, con timeout de 3 s y reconexión cada 3 s. En modo
IQ escribe `IB0`/`IB1` en cada ciclo; en modo M solo al cambiar o cada 500 ms. Si falla
una escritura, marca error pero sigue leyendo: **no hay watchdog para el PLC**.

## 4. Habilitar comunicación en TIA

1. CPU → Propiedades → Protección y seguridad → Mecanismos de conexión.
2. Marcar **Permitir acceso vía comunicación PUT/GET del interlocutor remoto**.
3. Compilar y cargar en PLCSIM.
4. CPU en **RUN**.

Sin PUT/GET, el proxy conecta pero no puede leer ni escribir.

## 5. Comprobación mínima

Antes de culpar al Ladder:

1. `GET /api/info` debe devolver el modo y la IP esperados.
2. `GET /api/tags` debe responder `200`, no `503`.
3. Forzar `X7` desde la página y verlo en la tabla de observación de TIA.
4. Accionar `Y0` desde TIA y ver la estrella en el modelo.

En la sesión del 2026-12-03 el pulso `Inicio` no movía salidas porque el driver
S7-PLCSIM estaba desconectado. Tras reconectar, `IB0 = 2#1010_0001` coincidió con
`X0`, `X5` y `X7`, y `Y4` respondió. El problema estaba en el enlace, no en el
programa.

## 6. Límites

- El modelo **no** protege la máquina: permite mover la estrella con bielas extendidas y
  llenar mientras gira.
- El enlace tiene latencia (del orden de 100 ms según el `LEEME` del curso). No es
  adecuado para lazos de tiempo crítico.
- El modelo no simula pérdida de comunicación, atasco ni emergencia real.
- La página puede frenarse si la pestaña pasa a segundo plano; el navegador limita los
  timers. Es una hipótesis consistente con la traza, no una causa aislada
  experimentalmente.
- No se publican `proxy.js`, `proxy_s7.js`, el HTML ni la escena: son material del curso
  o dependen de él.
