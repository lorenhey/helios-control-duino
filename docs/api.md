# API de la biblioteca / Library API

[Español](#español) · [English](#english)

---

## Español

Incluí la cabecera única:

```cpp
#include <HelioControlDuino.h>
using namespace heliocontrol;
```

### Componentes principales

- `HelioController`: máquina de estados, seguimiento y prioridades de seguridad.
- `ServoAxis`: driver gradual para servos de posición.
- `FourLdrSensor`: adquisición, sobremuestreo y filtrado de cuatro LDR.
- `DigitalSafetyInputs`: viento, emergencia y cuatro finales de carrera.
- `SerialConsole`: interfaz de operación por cualquier objeto `Stream`.
- `SolarCalculator`: azimut y elevación solar a partir de fecha y ubicación.

### Configuración mínima

```cpp
ServoAxis azimuth(9);
ServoAxis elevation(10);
FourLdrSensor light(A0, A1, A2, A3);
HelioController tracker(azimuth, elevation, light);

void setup() {
  ControllerConfig config = defaultControllerConfig();
  tracker.begin(config);
}

void loop() {
  tracker.update();
}
```

`update()` debe ejecutarse con frecuencia. No usa `delay()` ni bloquea durante
el movimiento.

### Hardware personalizado

Para usar otro actuador, implementá `AxisDriver`. Para usar otro sistema de
sensado o seguridad, implementá `LightSensor` o `SafetyInputs`. Las interfaces
no reservan memoria dinámica y pueden usarse en placas AVR con poca RAM.

Un `AxisDriver` debe:

- aceptar un objetivo dentro de su rango físico;
- avanzar de forma no bloqueante desde `update()`;
- informar su posición y objetivo;
- retener o detener el eje cuando se llama `stop()`.

### Posición solar

```cpp
LocalDateTime time = {2023, 1, 15, 12, 0, 0};
GeoLocation place = {-34.9214f, -57.9544f, -180};
SolarCoordinates sun = SolarCalculator::calculate(time, place);
```

El horario es local y `utcOffsetMinutes` incluye el desplazamiento horario
vigente. El azimut se expresa de 0° a 360° en sentido horario desde el norte y
la elevación respecto del horizonte. El cálculo no obtiene la hora por sí mismo;
un modo astronómico permanente necesita un RTC o una fuente horaria equivalente.

---

## English

Include the single umbrella header:

```cpp
#include <HelioControlDuino.h>
using namespace heliocontrol;
```

### Core components

- `HelioController`: state machine, tracking logic, and safety priorities.
- `ServoAxis`: slew-rate-limited driver for positional servos.
- `FourLdrSensor`: acquisition, oversampling, and filtering for four LDRs.
- `DigitalSafetyInputs`: wind, emergency stop, and four limit switches.
- `SerialConsole`: command interface over any `Stream` object.
- `SolarCalculator`: solar azimuth and elevation from date, time, and location.

### Minimal setup

```cpp
ServoAxis azimuth(9);
ServoAxis elevation(10);
FourLdrSensor light(A0, A1, A2, A3);
HelioController tracker(azimuth, elevation, light);

void setup() {
  ControllerConfig config = defaultControllerConfig();
  tracker.begin(config);
}

void loop() {
  tracker.update();
}
```

`update()` must be called frequently. It never calls `delay()` and does not
block during motion.

### Custom hardware

To use another actuator, implement `AxisDriver`. To use a different sensing or
safety subsystem, implement `LightSensor` or `SafetyInputs`. These interfaces
allocate no dynamic memory and are suitable for low-RAM AVR boards.

An `AxisDriver` must:

- accept a target within its physical travel range;
- advance non-blockingly inside `update()`;
- report its current position and target;
- hold or stop the axis when `stop()` is called.

### Solar position

```cpp
LocalDateTime time = {2023, 1, 15, 12, 0, 0};
GeoLocation place = {-34.9214f, -57.9544f, -180};
SolarCoordinates sun = SolarCalculator::calculate(time, place);
```

The timestamp is local time and `utcOffsetMinutes` includes the active UTC
offset. Azimuth is expressed from 0° to 360° clockwise from North, and
elevation is measured above the horizon. The calculator does not fetch time on
its own; continuous astronomical tracking requires an RTC or equivalent time
source.
