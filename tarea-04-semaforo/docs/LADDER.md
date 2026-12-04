# El Ladder del semáforo

Todo el programa está en `Main [OB1]`, en LAD, con **14 Networks**. La versión anterior
tenía 43 Networks; la reorganización agrupa rungs por responsabilidad sin cambiar las
ecuaciones.

## Las 14 Networks

| N.º | Nombre | Qué hace |
|---|---|---|
| 1 | Arranque y validación | Enclava `Marcha`/`SistemaActivo` mientras `Paro` esté en falso; valida `Etapa` entre 0 y 7. |
| 2 | Inicializar y parar | Si el sistema está detenido o la etapa es inválida, fuerza `Etapa = 0`. |
| 3 | Etapa del scan | Copia `Etapa` a `EtapaScan`. |
| 4–5 | Temporizadores y avance | Un `TON` por etapa; al vencer, avanza. De E7 vuelve a E0. |
| 6 | Marcas de etapa | Enciende `EsE0`…`EsE7`. |
| 7–10 | Parpadeo peatonal | Alterna dos `TON` de 500 ms en las etapas intermitentes. |
| 11–12 | Luces vehiculares | Calcula rojo, amarillo y verde de cada avenida. |
| 13–14 | Luces peatonales | Calcula rojo, verde fijo y verde intermitente. |

## Reglas de diseño

1. **Un solo escritor por salida.** Cada bobina (`R1`, `A1`, `V1`, …) se escribe en una
   sola Network. Si dos Networks escriben la misma bobina, gana la última del scan y el
   diagnóstico se vuelve imposible.
2. **Paro prioritario.** La condición de marcha es `(Marcha o SistemaActivo) y no Paro`.
3. **Una fuente de verdad para la etapa.** `Etapa` es el estado; `EtapaScan` es su copia
   al inicio del scan. Las transiciones comparan contra la copia y escriben `Etapa`.
4. **Temporizadores con instancia propia.** Cada `TON` tiene su bloque de datos; no se
   reutiliza una instancia entre etapas.
5. **Salidas calculadas, no enclavadas.** Las luces se derivan de la etapa actual.

## Tags principales

La tabla completa, con 37 tags, está en [`../ladder/tags.tsv`](../ladder/tags.tsv).

| Tag | Dirección | Función |
|---|---|---|
| `Marcha` | `%M0.0` | Arranca la secuencia |
| `Paro` | `%M0.1` | Detiene la secuencia (prioritario) |
| `SistemaActivo` | `%M0.2` | Estado enclavado |
| `Etapa` | `%MW2` | Etapa actual (0–7) |
| `EtapaScan` | `%MW4` | Copia de la etapa para el scan |
| `BlinkOn` / `BlinkScan` / `VentanaBlink` | `%M6.0`–`%M6.2` | Parpadeo peatonal |
| `EtapaValida` | `%M6.3` | La etapa está en rango |
| `EsE0`…`EsE7` | `%M8.0`–`%M8.7` | Marca de etapa activa |
| `R1`, `A1`, `V1` | `%Q0.0`–`%Q0.2` | Luces de la avenida 1 |
| `R2`, `A2`, `V2` | `%Q0.3`–`%Q0.5` | Luces de la avenida 2 |
| `Rp1`, `Vp1` | `%Q0.6`, `%Q0.7` | Peatonal 1 |
| `Rp2`, `Vp2` | `%Q1.0`, `%Q1.1` | Peatonal 2 |
| `ET_T_E0`…`ET_T_E7` | `%MD20`–`%MD48` | Tiempo transcurrido por etapa |
| `ET_T_BlinkOn`, `ET_T_BlinkOff` | `%MD52`, `%MD56` | Tiempo del parpadeo |

## El archivo `ladder/Main.xml`

Es una exportación **FlgNet V5** del bloque `Main [OB1]`. No es un dibujo: es un grafo.
Cada Network tiene una lista de `Parts` (contactos, bobinas, temporizadores,
comparadores) y una lista de `Wires` que indica las conexiones.

Para revisarlo sin TIA:

1. Localizar el `CompileUnit` de la Network.
2. Identificar cada `Part` (`SContact`, `SCoil`, `Eq`, `TON`, …).
3. Seguir los `Wires` desde la alimentación hasta la bobina.

La importación de este XML reemplaza el bloque completo y no siempre conserva el orden ni
los comentarios. Conviene probarla en un proyecto descartable.

## Lo que no se incluye

- El proyecto `.ap19` y los respaldos `.zap19`.
- Las páginas A3 exportadas desde TIA que formaban el anexo del informe.
- El video de la simulación.

Las dos primeras se excluyen por ser binarios propietarios; el video, por tamaño y
privacidad. El diagrama de tiempos del informe era una reconstrucción, no una medición.
