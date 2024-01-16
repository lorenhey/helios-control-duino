# helios-control-duino

[Español](#español) · [English](#english)

[![Versión](https://img.shields.io/badge/versión-2.1.0-blue.svg)](CHANGELOG.md)
[![Licencia CC0-1.0](https://img.shields.io/badge/licencia-CC0%201.0-lightgrey.svg)](LICENSE)

---

## Español

Controlador autónomo y configurable para seguidores solares construidos con
microcontroladores compatibles con Arduino. Funciona sin Internet ni servicios
en la nube y no requiere dependencias externas, salvo la biblioteca oficial
`Servo` incluida con el entorno Arduino.

El proyecto incluye una biblioteca reutilizable y un firmware de referencia
listo para un seguidor de dos ejes con:

- cuatro fotorresistencias (LDR) dispuestas en cuadrantes;
- dos servomotores, uno para azimut y otro para elevación;
- estacionamiento automático durante la noche;
- posición de resguardo ante viento;
- parada de emergencia y finales de carrera opcionales;
- movimientos graduales, sin pausas bloqueantes;
- control manual, diagnóstico y telemetría por puerto serie;
- cálculo astronómico de la posición solar, completamente offline.

### Puesta en marcha rápida

#### Materiales

- Arduino Uno, Nano, Mega u otra placa compatible;
- 2 servomotores adecuados para la carga mecánica;
- 4 LDR y 4 resistencias de 10 kΩ;
- una fuente regulada independiente para los servos;
- cables y una estructura de seguimiento de dos ejes.

Los servos **no deben alimentarse desde el pin de 5 V del Arduino**. Utilizá
una fuente externa dimensionada para su corriente y conectá su masa con `GND`
del Arduino.

#### Conexiones predeterminadas

| Elemento | Pin |
| --- | --- |
| LDR superior izquierda | A0 |
| LDR superior derecha | A1 |
| LDR inferior izquierda | A2 |
| LDR inferior derecha | A3 |
| Servo de azimut | 9 |
| Servo de elevación | 10 |
| LED de estado | LED_BUILTIN |

Las entradas de viento, parada y finales de carrera están deshabilitadas de
fábrica. En [docs/hardware.md](docs/hardware.md) se explica cómo conectarlas.

#### Instalación

1. Descargá el repositorio como ZIP.
2. En Arduino IDE, elegí **Programa > Incluir Librería > Añadir biblioteca
   .ZIP**.
3. Abrí `Archivo > Ejemplos > HelioControlDuino > BasicDualAxis` para una
   prueba rápida, o `CompleteController` para usar el controlador completo.
4. Revisá `config.h`, seleccioná la placa y cargá el programa.
5. Abrí el monitor serie a **115200 baudios** y ejecutá `STATUS`.

Antes de acoplar los servos a la estructura, realizá la calibración indicada en
[docs/calibration.md](docs/calibration.md).

### Estructura

```text
src/                         Biblioteca Arduino
examples/BasicDualAxis/      Ejemplo mínimo con cuatro LDR y dos servos
examples/CompleteController/ Firmware completo y configurable
examples/SolarPosition/      Cálculo astronómico sin conexión
docs/                        Cableado, calibración, comandos y diseño
scripts/                     Comandos de validación local
test/host/                   Pruebas ejecutables de la lógica de control
```

### Cómo funciona

Un pequeño separador en cruz proyecta sombra sobre los cuatro LDR. El
controlador compara izquierda con derecha y arriba con abajo. Si la diferencia
normalizada supera la zona muerta configurada, desplaza el eje correspondiente
un paso. El filtrado y la limitación de velocidad evitan oscilaciones y picos de
corriente.

La máquina de estados da prioridad a la seguridad:

1. parada de emergencia;
2. resguardo por viento;
3. órdenes manuales de parada, estacionamiento o movimiento;
4. estacionamiento nocturno;
5. seguimiento automático.

### Consola serie

El firmware completo acepta órdenes terminadas en salto de línea:

```text
HELP
STATUS
AUTO
PARK
STOW
STOP
MOVE 90 45
RESET
```

La referencia completa está en [docs/serial-commands.md](docs/serial-commands.md).

### Compatibilidad

La biblioteca sigue el formato 1.5 de Arduino y utiliza solamente API comunes
de Arduino y `Servo`. El flujo de integración continua compila los ejemplos y
el firmware para Arduino Uno y Mega 2560.

Las arquitecturas declaradas coinciden con las que admite la biblioteca
oficial `Servo`: AVR, megaAVR, SAM, SAMD, nRF52, STM32F4, Mbed, Renesas y
Zephyr. La matriz de validación de referencia se ejecuta en Uno y Mega 2560.

### Seguridad

helios-control-duino es un controlador de referencia y no reemplaza protecciones
eléctricas o mecánicas independientes. Para instalaciones exteriores o paneles
de potencia significativa son obligatorios finales de carrera físicos,
protección contra sobrecorriente, puesta a tierra, resguardo por viento y una
parada de emergencia que corte la energía de los actuadores. No conectes un
motor de potencia directamente a un pin del microcontrolador.

### Licencia

Dedicado al dominio público bajo [CC0 1.0 Universal](LICENSE).

Las contribuciones son bienvenidas. Consultá [CONTRIBUTING.md](CONTRIBUTING.md)
para conocer el flujo de desarrollo y [SECURITY.md](SECURITY.md) para informar
problemas de seguridad de forma privada.

---

## English

Autonomous, configurable controller for solar trackers built with
Arduino-compatible microcontrollers. Runs without Internet access or cloud
services and requires no external dependencies other than the official `Servo`
library bundled with the Arduino environment.

The project includes a reusable library and a reference firmware ready for a
dual-axis tracker with:

- four light-dependent resistors (LDRs) arranged in quadrants;
- two servo motors, one for azimuth and one for elevation;
- automatic night parking;
- wind-stow safety position;
- optional emergency stop and limit switches;
- gradual, non-blocking axis motion;
- manual control, diagnostics, and telemetry over serial;
- fully offline astronomical solar position calculation.

### Quick start

#### Materials

- Arduino Uno, Nano, Mega, or another compatible board;
- 2 servo motors rated for the mechanical load;
- 4 LDRs and 4 10 kΩ resistors;
- an independent regulated power supply for the servos;
- wiring and a dual-axis tracking structure.

Servos **must not be powered from the Arduino 5 V pin**. Use an external power
supply sized for their stall current and tie its ground to Arduino `GND`.

#### Default wiring

| Component | Pin |
| --- | --- |
| Top-left LDR | A0 |
| Top-right LDR | A1 |
| Bottom-left LDR | A2 |
| Bottom-right LDR | A3 |
| Azimuth servo | 9 |
| Elevation servo | 10 |
| Status LED | LED_BUILTIN |

Wind, emergency-stop, and limit-switch inputs are disabled by default. See
[docs/hardware.md](docs/hardware.md) for wiring instructions.

#### Installation

1. Download the repository as a ZIP archive.
2. In Arduino IDE, select **Sketch > Include Library > Add .ZIP Library**.
3. Open `File > Examples > HelioControlDuino > BasicDualAxis` for a quick test,
   or `CompleteController` for the full controller firmware.
4. Review `config.h`, select your board, and upload the sketch.
5. Open the serial monitor at **115200 baud** and run `STATUS`.

Before mechanically coupling the servos to the frame, perform the calibration
procedure in [docs/calibration.md](docs/calibration.md).

### Structure

```text
src/                         Arduino library
examples/BasicDualAxis/      Minimal example with four LDRs and two servos
examples/CompleteController/ Full configurable firmware
examples/SolarPosition/      Offline astronomical calculation
docs/                        Wiring, calibration, commands, and design
scripts/                     Local validation scripts
test/host/                   Host-executable control logic tests
```

### How it works

A small cross-shaped baffle casts shadow onto the four LDRs. The controller
compares left against right and top against bottom. When the normalized
difference exceeds the configured deadband, it steps the corresponding axis.
Filtering and slew-rate limiting prevent oscillations and current spikes.

The state machine prioritizes safety:

1. emergency stop;
2. wind stow;
3. manual stop, park, or move commands;
4. night park;
5. automatic tracking.

### Serial console

The full firmware accepts newline-terminated commands:

```text
HELP
STATUS
AUTO
PARK
STOW
STOP
MOVE 90 45
RESET
```

See [docs/serial-commands.md](docs/serial-commands.md) for the full reference.

### Compatibility

The library follows Arduino 1.5 format and uses only standard Arduino APIs and
`Servo`. Continuous integration compiles the examples and reference firmware
for Arduino Uno and Mega 2560.

The declared architectures match those supported by the official `Servo`
library: AVR, megaAVR, SAM, SAMD, nRF52, STM32F4, Mbed, Renesas, and Zephyr.
The reference validation matrix runs on Uno and Mega 2560.

### Safety

helios-control-duino is a reference controller and does not replace independent
electrical or mechanical protections. For outdoor installations or significant
panel loads, physical limit switches, overcurrent protection, grounding, wind
stow, and a hardwired emergency stop that cuts actuator power are mandatory.
Never connect a power motor directly to a microcontroller pin.

### License

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE).

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
development workflow and [SECURITY.md](SECURITY.md) to report security issues
privately.
