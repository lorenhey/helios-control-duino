# Diseño del controlador / Controller Design

[Español](#español) · [English](#english)

---

## Español

### Prioridades

El ciclo principal actualiza siempre los drivers de eje y después evalúa, en
orden, las condiciones que pueden impedir el seguimiento:

```text
parada de emergencia o conflicto de límites
                    │
                    ▼
                  FALLA

alarma de viento ──► RESGUARDO ──► demora de recuperación
                                         │
                                         ▼
orden manual ──► STOP / PARK / STOW / MOVE
                                         │
                                         ▼
luz insuficiente ──► espera ──► estacionamiento nocturno
                                         │
                                         ▼
                              seguimiento automático
```

### Control por luz

Para cada eje se calcula una diferencia normalizada:

```text
error azimut = 100 × (izquierda - derecha) / suma de los cuatro LDR
error elevación = 100 × (arriba - abajo) / suma de los cuatro LDR
```

La normalización hace que la zona muerta sea útil tanto con cielo despejado
como nublado. Sólo se ordena un paso cuando el valor absoluto supera esa zona.
El `ServoAxis` limita después la velocidad física del objetivo.

### Temporización

Todas las demoras se calculan con restas de enteros sin signo, por lo que siguen
funcionando correctamente cuando `millis()` desborda. Ninguna transición usa
esperas bloqueantes.

### Alcance

La implementación de referencia conoce la posición ordenada al servo, no la
posición mecánica real. Para estructuras pesadas o sistemas donde una falla de
movimiento sea peligrosa se debe usar un `AxisDriver` con encoder y supervisión
independiente.

---

## English

### Priorities

The main loop always updates the axis drivers first and then evaluates, in
order, the conditions that can override tracking:

```text
emergency stop or limit-switch conflict
                    │
                    ▼
                  FAULT

wind alarm ──► WIND_STOW ──► recovery delay
                                   │
                                   ▼
manual command ──► STOP / PARK / STOW / MOVE
                                   │
                                   ▼
insufficient light ──► wait ──► night park
                                   │
                                   ▼
                            automatic tracking
```

### Optical tracking control

For each axis, a normalized difference is computed:

```text
azimuth error = 100 × (left - right) / sum of all four LDRs
elevation error = 100 × (top - bottom) / sum of all four LDRs
```

Normalization keeps the deadband effective under both clear and overcast skies.
A step is commanded only when the absolute error exceeds the deadband.
`ServoAxis` then limits the physical slew rate toward the target.

### Timing

All delays are computed using unsigned integer subtraction, so they remain
correct across `millis()` rollovers. No state transition uses blocking waits.

### Scope

The reference implementation tracks the commanded servo angle rather than true
mechanical position. For heavy structures or systems where motion faults pose a
hazard, use an `AxisDriver` with encoder feedback and independent supervision.
