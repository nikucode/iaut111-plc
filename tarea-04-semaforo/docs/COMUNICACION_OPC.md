# Comunicación OPC y pantalla

Cadena usada para llevar el estado del PLC simulado hasta una pantalla:

```text
TIA Portal V19 → S7-PLCSIM → NetToPLCSim:102 → KEPServerEX → Quick Client → Infilink
```

## 1. Antes de empezar

- El programa debe estar descargado y en **RUN** en PLCSIM. En STOP no hay nada que leer.
- La pantalla y el servidor OPC van en el mismo equipo que PLCSIM.
- Conviene tener a mano [`../ladder/tags.tsv`](../ladder/tags.tsv) para escribir las
  direcciones una por una.

## 2. NetToPLCSim

NetToPLCSim publica la CPU virtual en la red local. Sin él, el servidor OPC no tiene a
qué conectarse.

Configuración típica:

```ini
[Station_1]
Name=Semaforo
NetworkIpAddress=<IP-del-adaptador-del-PC>
PlcsimIpAddress=192.168.0.1
PlcsimRackNumber=0
PlcsimSlotNumber=1
TsapCheckEnabled=False
```

Pasos:

1. Abrir NetToPLCSim y agregar una estación.
2. Elegir el **adaptador de red** del equipo, no la interfaz de PLCSIM.
3. Del lado de PLCSIM usar `192.168.0.1`, rack 0, slot 1 (valores por defecto de una
   CPU S7-1200 simulada).
4. Iniciar el servidor. Debe mostrar **RUNNING** y **Port 102 OK**.

### Lección aprendida

Si NetToPLCSim no lista la instancia, el problema suele ser el **adaptador de red**, no
el programa del PLC. En el equipo de laboratorio había varias interfaces; solo una tenía
la red usada por PLCSIM. Comparar con `ipconfig` y seleccionar la correcta resolvió el
caso.

## 3. KEPServerEX

Se configura en tres niveles: **canal → dispositivo → tags**.

1. **Canal:** driver **Siemens TCP/IP Ethernet**.
2. **Dispositivo:** dirección IP que entrega NetToPLCSim, modelo S7-1200, rack 0, slot 1.
3. **Tags:** uno por variable, con la dirección de la planilla.

| Tag | Dirección | Tag | Dirección |
|---|---|---|---|
| `Marcha` | `M0.0` | `R1` | `Q0.0` |
| `Paro` | `M0.1` | `A1` | `Q0.1` |
| `SistemaActivo` | `M0.2` | `V1` | `Q0.2` |
| `Etapa` | `MW2` | `R2` | `Q0.3` |
| `EtapaScan` | `MW4` | `A2` | `Q0.4` |
| `EtapaValida` | `M6.3` | `V2` | `Q0.5` |
| | | `Rp1` | `Q0.6` |
| | | `Vp1` | `Q0.7` |
| | | `Rp2` | `Q1.0` |
| | | `Vp2` | `Q1.1` |

Un tag de prueba apuntando a la misma dirección que `R1` no rompe la comunicación, pero
confunde el diagnóstico. Se retiró para que la tabla refleje la versión final.

## 4. Quick Client

Quick Client responde una sola pregunta: **¿el servidor está leyendo bien el PLC?**

Los ítems tienen la forma `canal.dispositivo.tag`:

```text
Canal_Semaforo.PLC_Semaforo.R1
Canal_Semaforo.PLC_Semaforo.V1
Canal_Semaforo.PLC_Semaforo.Etapa
```

Con `Marcha` en verdadero se observa cómo cambian los valores solos: avenida 2 en verde,
luego amarillo, el segundo de rojo simultáneo y el turno de la avenida 1.

Quick Client se usó solo para **leer**. `Marcha` y `Paro` se manejaron desde la tabla de
observación de TIA.

## 5. Infilink

Infilink se trabaja en **modo Design** y se ejecuta en **Run**.

1. Crear un proyecto y **guardarlo antes de empezar**.
2. Colocar una imagen de base del cruce.
3. Agregar los indicadores y asociar cada uno a su tag.
4. Pasar a Run.

En Run la pantalla siguió al programa: avance por etapas, rojos simultáneos y parpadeo
peatonal.

## 6. Diagnóstico rápido

| Síntoma | Causa probable | Qué revisar |
|---|---|---|
| NetToPLCSim no lista la instancia | Adaptador equivocado | `ipconfig`; elegir la interfaz correcta |
| Sin `Port 102 OK` | PLCSIM en STOP o puerto ocupado | CPU en RUN; cerrar otras instancias |
| El servidor no conecta | IP, rack o slot incorrectos | IP de NetToPLCSim; rack 0, slot 1 |
| Tags en `Bad` | Canal o dispositivo mal configurado | Probar en Quick Client antes que en la pantalla |
| La pantalla no muestra nada | Proyecto sin guardar o tag sin asociar | Guardar; revisar asociaciones |
| Un botón no se deja seleccionar | Control genérico sin nombre visible | Propiedades del control |

## 7. Alcance y límites

- Se comprobó que la pantalla **refleja** el estado del PLC.
- No se midieron tiempos desde la pantalla.
- No se probó la caída del servidor OPC ni la reconexión automática.
- La pantalla no se usó para comandos.
- El driver Siemens de KEPServerEX estaba en **evaluación con vencimiento 2026-11-23**.
  Después de esa fecha la cadena no se puede repetir sin otra licencia.

No se publican archivos de configuración del servidor OPC ni claves de licencia.
