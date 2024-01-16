# Hardware y cableado / Hardware and Wiring

[Español](#español) · [English](#english)

---

## Español

### Configuración de referencia

El firmware incluido está preparado para un seguidor de dos ejes accionado por
servos de posición de 0° a 180°. Para motores DC, actuadores lineales o motores
paso a paso se debe implementar la interfaz `AxisDriver`; la lógica de
seguimiento no necesita cambios.

#### Pines predeterminados

| Señal | Arduino Uno/Nano/Mega | Estado inicial |
| --- | --- | --- |
| LDR superior izquierda | A0 | habilitado |
| LDR superior derecha | A1 | habilitado |
| LDR inferior izquierda | A2 | habilitado |
| LDR inferior derecha | A3 | habilitado |
| Señal servo azimut | D9 | habilitado |
| Señal servo elevación | D10 | habilitado |
| Alarma de viento | configurable | deshabilitado |
| Parada de emergencia | configurable | deshabilitado |
| Finales de carrera | configurables | deshabilitados |

Todos los pines se cambian en
`examples/CompleteController/config.h`.

### Sensor de cuatro LDR

Colocá los cuatro sensores en una matriz de 2 × 2 y un separador opaco en cruz
entre ellos:

```text
          parte superior
        ┌────────┬────────┐
        │   A0   │   A1   │
        │ sup izq│ sup der│
        ├────────┼────────┤
        │   A2   │   A3   │
        │ inf izq│ inf der│
        └────────┴────────┘
          salida de cables
```

Cada LDR forma un divisor resistivo:

```text
5 V ── LDR ──┬── entrada analógica
             │
            10 kΩ
             │
GND ─────────┘
```

Con este circuito, una iluminación mayor produce una lectura mayor. Si el LDR y
la resistencia están intercambiados, configurá `LDR_INVERT_READINGS = true`.

El separador debe ser perpendicular a la placa de sensores, tener entre 15 y
30 mm de alto y proyectar una diferencia apreciable cuando el conjunto no
apunta al Sol. Los cuatro LDR deben ser del mismo modelo y quedar lo más cerca
posible entre sí.

### Servos y alimentación

Las salidas D9 y D10 son únicamente señales de control. Conectá:

- señal de azimut a D9;
- señal de elevación a D10;
- positivo de ambos servos a una fuente regulada externa;
- negativos de la fuente, los servos y Arduino a una masa común.

Agregá un capacitor electrolítico cerca de los servos y dimensioná cables,
fuente y fusible para la corriente de bloqueo. Nunca alimentes un servo de
potencia desde el regulador de la placa.

### Entradas de seguridad

Las entradas opcionales trabajan por defecto como contactos normalmente
cerrados hacia masa mediante `INPUT_PULLUP` y lógica activa en nivel bajo. Esta
configuración permite detectar un cable cortado como condición inactiva sólo si
se añade supervisión eléctrica externa; en instalaciones críticas se recomienda
un relé de seguridad dedicado.

Ejemplo de asignación:

```cpp
static const int8_t PIN_WIND_ALARM = 2;
static const int8_t PIN_EMERGENCY_STOP = 3;
static const int8_t PIN_AZIMUTH_MINIMUM = 4;
static const int8_t PIN_AZIMUTH_MAXIMUM = 5;
static const int8_t PIN_ELEVATION_MINIMUM = 6;
static const int8_t PIN_ELEVATION_MAXIMUM = 7;
```

El disparo por viento ordena la posición de resguardo y el sistema sólo retoma
la operación después del tiempo de recuperación configurado. La parada de
emergencia queda registrada como falla; se libera con `RESET` después de retirar
la condición insegura.

### Actuadores de potencia

No conectes relés, motores, contactores ni actuadores lineales directamente a
los pines. Usá drivers con aislamiento y protecciones adecuadas. Una instalación
exterior debe contemplar, como mínimo:

- finales de carrera cableados también en el circuito de potencia;
- fusibles o disyuntores y protección contra sobrecorriente;
- corte físico de emergencia;
- sensor de viento independiente;
- puesta a tierra, protección contra sobretensiones y gabinete estanco;
- topes mecánicos que no dependan del software.

---

## English

### Reference configuration

The bundled firmware targets a dual-axis tracker driven by 0° to 180°
positional servos. For DC motors, linear actuators, or steppers, implement the
`AxisDriver` interface; the tracking logic requires no changes.

#### Default pinout

| Signal | Arduino Uno/Nano/Mega | Default state |
| --- | --- | --- |
| Top-left LDR | A0 | enabled |
| Top-right LDR | A1 | enabled |
| Bottom-left LDR | A2 | enabled |
| Bottom-right LDR | A3 | enabled |
| Azimuth servo signal | D9 | enabled |
| Elevation servo signal | D10 | enabled |
| Wind alarm | configurable | disabled |
| Emergency stop | configurable | disabled |
| Limit switches | configurable | disabled |

All pins can be edited in `examples/CompleteController/config.h`.

### Four-LDR sensor

Arrange the four sensors in a 2 × 2 matrix separated by an opaque cross baffle:

```text
               top
        ┌────────┬────────┐
        │   A0   │   A1   │
        │top left│top rgt │
        ├────────┼────────┤
        │   A2   │   A3   │
        │bot left│bot rgt │
        └────────┴────────┘
            cable exit
```

Each LDR forms a resistive voltage divider:

```text
5 V ── LDR ──┬── analog input
             │
            10 kΩ
             │
GND ─────────┘
```

With this circuit, higher illumination yields a higher ADC reading. If the LDR
and resistor are swapped, set `LDR_INVERT_READINGS = true`.

The baffle should be perpendicular to the sensor board, 15 to 30 mm tall, and
cast a clear shadow difference when off-axis from the Sun. All four LDRs should
be the same model and mounted as close together as practical.

### Servos and power

Outputs D9 and D10 carry control signals only. Wire:

- azimuth signal to D9;
- elevation signal to D10;
- positive supply of both servos to an external regulated power supply;
- power-supply ground, servo grounds, and Arduino `GND` together.

Place an electrolytic decoupling capacitor near the servos and size wiring,
supply, and fuse for stall current. Never power a load-bearing servo from the
board's onboard regulator.

### Safety inputs

Optional safety inputs default to normally-closed contacts to ground using
`INPUT_PULLUP` and active-low logic. Detecting a broken wire as an inactive
condition requires external electrical supervision; for critical installations,
a dedicated safety relay is recommended.

Example pin assignment:

```cpp
static const int8_t PIN_WIND_ALARM = 2;
static const int8_t PIN_EMERGENCY_STOP = 3;
static const int8_t PIN_AZIMUTH_MINIMUM = 4;
static const int8_t PIN_AZIMUTH_MAXIMUM = 5;
static const int8_t PIN_ELEVATION_MINIMUM = 6;
static const int8_t PIN_ELEVATION_MAXIMUM = 7;
```

A wind alarm commands the stow position and the controller resumes tracking
only after the configured recovery delay. An emergency stop latches a fault
state; clear it with `RESET` after removing the unsafe condition.

### Power actuators

Never connect relays, motors, contactors, or linear actuators directly to MCU
pins. Use isolated drivers with proper protection. An outdoor installation must
include at minimum:

- limit switches also wired directly in the power circuit;
- fuses or circuit breakers and overcurrent protection;
- hardwired emergency power disconnect;
- independent wind sensor;
- grounding, surge protection, and weatherproof enclosure;
- mechanical hard stops independent of software.
