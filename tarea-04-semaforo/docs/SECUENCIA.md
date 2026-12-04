# Secuencia del semáforo

## Ciclo de 42 segundos

Ocho etapas, cada una con su propio `TON`. Al terminar `E7` se vuelve a `E0`.

| Etapa | Duración | Avenida 1 | Avenida 2 | Peatonal |
|---|---|---|---|---|
| E0 | 1 s | Rojo | Rojo | — |
| E1 | 15 s | Rojo | Verde | Peatón 2: verde fijo |
| E2 | 3 s | Rojo | Verde | Peatón 2: intermitente |
| E3 | 6 s | Rojo | Amarillo | Peatón 2: intermitente |
| E4 | 1 s | Rojo | Rojo | — |
| E5 | 7 s | Verde | Rojo | Peatón 1: verde fijo |
| E6 | 3 s | Verde | Rojo | Peatón 1: intermitente |
| E7 | 6 s | Amarillo | Rojo | Peatón 1: intermitente |

## Aritmética de los totales

El enunciado entrega los totales por avenida y el ciclo; no entrega la duración de cada
etapa. El reparto es una decisión de diseño:

- **Avenida 1:** verde `7 + 3 = 10 s`, amarillo `6 s`, rojo `1 + 15 + 3 + 6 + 1 = 26 s`.
- **Avenida 2:** verde `15 + 3 = 18 s`, amarillo `6 s`, rojo `1 + 7 + 3 + 6 + 1 = 18 s`.
- **Ciclo:** `1 + 15 + 3 + 6 + 1 + 7 + 3 + 6 = 42 s`.

Los dos intervalos de rojo simultáneo (`E0` y `E4`) son la separación de seguridad: una
avenida pierde el verde antes de que la otra lo reciba.

## Diagrama

```mermaid
flowchart LR
    E0["E0 · 1 s<br/>ambas rojo"] --> E1["E1 · 15 s<br/>A2 verde"]
    E1 --> E2["E2 · 3 s<br/>A2 verde"]
    E2 --> E3["E3 · 6 s<br/>A2 amarillo"]
    E3 --> E4["E4 · 1 s<br/>ambas rojo"]
    E4 --> E5["E5 · 7 s<br/>A1 verde"]
    E5 --> E6["E6 · 3 s<br/>A1 verde"]
    E6 --> E7["E7 · 6 s<br/>A1 amarillo"]
    E7 --> E0
```

El diagrama representa la secuencia **programada**, no una medición del PLC.

## Salidas

| Salida | Dirección | Activa en |
|---|---|---|
| `R1` | `%Q0.0` | E0–E4 |
| `A1` | `%Q0.1` | E7 |
| `V1` | `%Q0.2` | E5–E6 |
| `R2` | `%Q0.3` | E0, E4–E7 |
| `A2` | `%Q0.4` | E3 |
| `V2` | `%Q0.5` | E1–E2 |
| `Rp1` | `%Q0.6` | E0–E4 |
| `Vp1` | `%Q0.7` | E5–E6 fijo; E7 intermitente |
| `Rp2` | `%Q1.0` | E0, E4–E7 |
| `Vp2` | `%Q1.1` | E1–E2 fijo; E3 intermitente |

## Marcha y paro

- `Marcha` (`%M0.0`) se enclava; no hace falta mantenerla.
- `Paro` (`%M0.1`) tiene prioridad: con paro activo no se enclava la marcha.
- Al detenerse, la etapa vuelve a `E0` y los temporizadores se reinician.
- En la versión de simulación, marcha y paro son marcas internas para poder cambiarlas
  desde la tabla de observación. La planilla del curso proponía entradas físicas.

## Transiciones

```mermaid
stateDiagram-v2
    [*] --> E0
    E0 --> E1: TON 1 s
    E1 --> E2: TON 15 s
    E2 --> E3: TON 3 s
    E3 --> E4: TON 6 s
    E4 --> E5: TON 1 s
    E5 --> E6: TON 7 s
    E6 --> E7: TON 3 s
    E7 --> E0: TON 6 s
    E0 --> E0: Paro
```

Cada transición usa `EtapaScan`, la copia de `Etapa` capturada al inicio del scan, para
que un cambio de etapa no se evalúe dos veces en el mismo ciclo.
