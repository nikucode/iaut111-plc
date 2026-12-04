# IAUT111 — Portafolio de automatización industrial

Tres soluciones académicas de control secuencial desarrolladas para **Siemens S7-1200**
con **TIA Portal V19**, **S7-PLCSIM**, Factory I/O y comunicación OPC. El repositorio
prioriza trazabilidad: separa diseño, compilación, simulación y validación, y publica
artefactos propios revisables sin redistribuir proyectos TIA ni material del curso.

> Los estados `DISEÑADO`, `COMPILADO`, `SIMULADO` y `VALIDADO` siguen criterios
> explícitos: [criterios de validación](docs/CRITERIOS_DE_VALIDACION.md).

## Vista rápida

| Estacionamiento — escena Factory I/O | Semáforo — ciclo de 42 s | Dosificadora — puente de E/S |
|---|---|---|
| ![Vista del estacionamiento](tarea-03-estacionamiento/evidencias/vista-escena.png) | ![Diagrama temporal del semáforo](tarea-04-semaforo/evidencias/diagrama-tiempos.png) | ![Vista del puente de E/S](solemne-dosificadora-rotativa/evidencias/vista-puente-io.png) |
| 18 Networks · 69 tags · 16 cupos | 14 Networks · 37 tags · 8 etapas | 31 Networks · 11 entradas · 7 salidas |

Las miniaturas de Factory I/O son las vistas embebidas en las escenas publicadas. La
escena de la dosificadora es un **panel puente**; la mecánica se representa en un modelo
HTML externo que no forma parte de esta publicación.

## Proyectos y evidencia

| Proyecto | Problema y decisión principal | Estado acreditado | Artefactos clave |
|---|---|---|---|
| [Tarea 3 — Estacionamiento](tarea-03-estacionamiento/) | Dos carriles, barreras, conteo 0..16 y prioridad de salida. Diseño por eventos y un escritor por actuador. | **COMPILADO** histórico: 0 errores, 1 advertencia. Sin simulación registrada. | [18 Networks](tarea-03-estacionamiento/docs/LADDER.md), [69 tags](tarea-03-estacionamiento/ladder/tags.tsv), [3 DB](tarea-03-estacionamiento/ladder/db/), [escena](tarea-03-estacionamiento/escena/estacionamiento.factoryio), [compilación](tarea-03-estacionamiento/evidencias/COMPILACION_20261105.md) |
| [Tarea 4 — Semáforo](tarea-04-semaforo/) | Cruce de dos vías y peatones. Ocho etapas, `EtapaScan` y temporizadores independientes. | **COMPILADO** y **SIMULADO** según evidencia histórica; validación parcial. | [Main.xml](tarea-04-semaforo/ladder/Main.xml), [37 tags](tarea-04-semaforo/ladder/tags.tsv), [diagrama](tarea-04-semaforo/evidencias/diagrama-tiempos.png), [resultados](tarea-04-semaforo/pruebas/RESULTADOS.md) |
| [Solemne — Dosificadora](solemne-dosificadora-rotativa/) | Estrella de 8 posiciones, purga, llenado y extracción. Interlocks mecánicos y secuencia serial. | **COMPILADO** histórico; **SIMULADO PARCIAL**; no validado. | [31 Networks](solemne-dosificadora-rotativa/docs/NETWORKS_SERIAL.md), [mapa E/S](solemne-dosificadora-rotativa/docs/MAPA_SENALES.md), [escena puente](solemne-dosificadora-rotativa/escena/puente-io.factoryio), [traza](solemne-dosificadora-rotativa/evidencias/traza-serial-20261203.jsonl) |

## Arquitectura común

```mermaid
flowchart LR
    R[Requisitos y mapa E/S] --> L[Ladder / FlgNet]
    L --> T[TIA Portal V19]
    T --> P[S7-PLCSIM]
    P --> F[Factory I/O]
    P --> O[OPC / proxy]
    F --> V[Visualización del proceso]
    O --> V
    L --> Q[Pruebas estructurales offline]
```

Cada solución mantiene una fuente de verdad para el estado, limita escritores por salida
y documenta por separado los resultados de Siemens y los del intérprete offline.

## Competencias demostradas

- Diseño de secuencias Ladder, interlocks, prioridades y temporización IEC.
- Mapeo de E/S digitales y numéricas; integración PLC–simulador–visualización.
- Exportación e inspección de FlgNet XML mediante TIA Portal Openness.
- Diagnóstico por capas, trazas de señales y pruebas de regresión offline.
- Gestión de versiones y evidencia: resultados, límites y procedencia explícitos.

## Tecnologías

| Capa | Herramientas |
|---|---|
| Control | Siemens S7-1200, LAD, TIA Portal/Openness V19 |
| Simulación | S7-PLCSIM V19, Factory I/O 2.5.10 |
| Comunicación | NetToPLCSim, OPC, Web API y proxy HTTP/S7 |
| Evidencia | XML FlgNet, TSV, JSON/JSONL, Mermaid, C# y PowerShell |

## Metodología

1. Traducir requisitos a señales, estados e invariantes.
2. Diseñar la secuencia y resolver prioridades antes de implementar.
3. Mantener un único escritor por actuador y temporizadores con instancia propia.
4. Compilar en una copia controlada y conservar evidencia verificable.
5. Simular por capas; registrar trazas y distinguir observación de inferencia.
6. Publicar solo material propio, anonimizado y con límites reproducibles.

## Reproducción

- **Tarea 3:** revisar las 18 Networks, crear los 69 tags y tres DB; el OB1 completo no
  se publica porque su Network 1 depende de `FC9000`, bloque del curso.
- **Tarea 4:** crear un proyecto V19, cargar los 37 tags e importar
  [`Main.xml`](tarea-04-semaforo/ladder/Main.xml) en un OB1 vacío.
- **Dosificadora:** abrir la escena puente en Factory I/O 2.5.10 para revisar el mapeo;
  la traza permite analizar la prueba histórica sin ejecutar el sistema.

No se ejecutaron nuevas compilaciones ni simulaciones para preparar esta publicación.
Consulte el [entorno](docs/ENTORNO_DE_TRABAJO.md) y cada `ESTADO.md` antes de reproducir.

## Limitaciones y aprendizajes

- Compilar prueba consistencia estructural, no comportamiento.
- Las pruebas offline no sustituyen a Siemens ni certifican seguridad industrial.
- Tarea 3 carece de campaña funcional; Tarea 4 no tiene medición instrumentada del ciclo.
- La dosificadora solo acredita tres extracciones de purga, una terminada por timeout.
- No se incluyen proyectos TIA, FC9000, plantillas, videos ni material del profesor.

## Navegación

```text
docs/                              criterios, entorno y referencias
tarea-03-estacionamiento/          diseño, tags, DB, escena y compilación
tarea-04-semaforo/                 OB1 XML, tags, diagrama y pruebas
solemne-dosificadora-rotativa/     arquitectura, escena puente, trazas y resultados
CONTRIBUTING.md                    procedencia, privacidad y exclusiones
```

## Autoría, referencias y permisos

Contenido propio publicado bajo el alias **nikucode**. Las referencias técnicas están en
[`docs/REFERENCIAS.md`](docs/REFERENCIAS.md). Los componentes del curso y de terceros se
mencionan únicamente como dependencias y no se redistribuyen. No existe aún una licencia
explícita; por tanto, el repositorio no concede derechos de reutilización.
