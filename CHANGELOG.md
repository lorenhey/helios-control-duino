# Historial de cambios / Changelog

[Español](#español) · [English](#english)

---

## Español

### 2.1.0 - 2023-10-15

- **Mesa de Control Interactiva (Workbench Web)**: Aplicación web 100% offline ejecutable localmente (`index.html`).
- **Visualizador 2D/3D del Seguidor**: Gráficos SVG en tiempo real con proyección de bóveda celeste, vector normal del panel $\vec{n}$, vector solar $\vec{s}$ y rayo de incidencia.
- **Sensor Óptico de 4 Cuadrantes**: Modelado de sombra por separador en cruz con barras de lux y medidores de error normalizado con umbrales de zona muerta (deadband).
- **Simulador de Máquina de Estados**: Control de modos (`AUTO`, `PARK`, `STOW`, `MANUAL`, `STOP`, `RESET`), parada de emergencia (E-STOP) y umbral de viento.
- **Cálculo Astronómico Meeus (SolarCalculator)**: Calculador offline de coordenadas solares con presets geográficos (La Plata, Buenos Aires, Córdoba, Atacama, Madrid, Ecuador Solar), declinación, ecuación del tiempo y vinculación en vivo al seguidor.
- **Modelo de Rendimiento Energético**: Curva horaria de 24 horas comparativa entre seguidor de dos ejes (Dual-Axis) y panel fijo con inclinación óptima (+25% a +57% de ganancia según estación).
- **Monitor Serie Virtual**: Emulador interactivo de comandos a 115200 baudios idéntico a `HelioSerial.cpp`.
- **Generador de Sketch C++**: Configuración interactiva de pines y exportación de firmware compilable listo para Arduino IDE.
- **Suites de Pruebas Automatizadas**: 8 pruebas unitarias en Node.js (`test_helios_engine.js`) y 3 en Python (`test_helios_engine.py`) integradas en CI/CD con GitHub Actions.

### 1.0.0 - 2020-08-10

- Biblioteca Arduino con controlador no bloqueante de dos ejes.
- Seguimiento diferencial mediante cuatro LDR con filtrado y zona muerta.
- Estacionamiento nocturno y resguardo por viento.
- Entradas opcionales de emergencia y finales de carrera.
- Control gradual de servos y límites configurables.
- Consola serie para operación y diagnóstico.
- Cálculo offline de azimut y elevación solar.
- Firmware de referencia, ejemplos, documentación y validación automática.

---

## English

### 2.1.0 - 2023-10-15

- **Interactive Control Workbench (Web Workbench)**: 100% offline web application runnable locally (`index.html`).
- **2D/3D Tracker Visualizer**: Real-time SVG graphics with sky-dome projection, panel normal vector $\vec{n}$, solar vector $\vec{s}$, and incident ray.
- **4-Quadrant Optical Sensor**: Cross-baffle shadow modeling with lux bars and normalized error meters with deadband thresholds.
- **State Machine Simulator**: Mode controls (`AUTO`, `PARK`, `STOW`, `MANUAL`, `STOP`, `RESET`), emergency stop (E-STOP), and wind threshold.
- **Meeus Astronomical Calculation (SolarCalculator)**: Offline solar coordinate calculator with geographic presets (La Plata, Buenos Aires, Córdoba, Atacama, Madrid, Solar Equator), declination, equation of time, and live link to the tracker.
- **Energy Yield Model**: 24-hour comparative curve between a dual-axis tracker and a fixed panel at optimum tilt (+25% to +57% gain depending on season).
- **Virtual Serial Monitor**: Interactive 115200-baud command emulator matching `HelioSerial.cpp`.
- **C++ Sketch Generator**: Interactive pinout configuration and export of compilable firmware ready for Arduino IDE.
- **Automated Test Suites**: 8 Node.js unit tests (`test_helios_engine.js`) and 3 Python tests (`test_helios_engine.py`) integrated into GitHub Actions CI/CD.

### 1.0.0 - 2020-08-10

- Arduino library with non-blocking dual-axis controller.
- Four-LDR differential tracking with filtering and deadband.
- Night parking and wind stow protection.
- Optional emergency-stop and limit-switch inputs.
- Gradual servo control and configurable travel limits.
- Serial console for operation and diagnostics.
- Offline solar azimuth and elevation calculation.
- Reference firmware, examples, documentation, and automated validation.
