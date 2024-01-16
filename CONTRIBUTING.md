# Contribuir a HelioControlDuino / Contributing to HelioControlDuino

[Español](#español) · [English](#english)

---

## Español

Gracias por ayudar a mejorar el controlador. Los cambios deben conservar el
funcionamiento autónomo, el uso no bloqueante y la compatibilidad con placas de
recursos limitados.

### Antes de empezar

1. Buscá si ya existe un reporte relacionado.
2. Para fallas de seguridad, seguí [SECURITY.md](SECURITY.md) y no abras un
   reporte público.
3. Para cambios grandes, describí primero el caso de uso y el hardware
   involucrado.

### Desarrollo

- Evitá memoria dinámica en el ciclo de control.
- No uses `delay()` en la lógica que se ejecuta continuamente.
- Mantené las protecciones y límites por encima de las órdenes de seguimiento.
- Documentá pines, unidades, rangos y supuestos de hardware.
- Añadí o actualizá pruebas cuando cambie la máquina de estados o el cálculo.

### Verificación

Con Arduino CLI disponible en `PATH`, ejecutá en PowerShell:

```powershell
./scripts/verify.ps1
```

El script instala el core AVR y compila todos los ejemplos para Arduino Uno y
Mega 2560. La integración continua también ejecuta las pruebas de lógica y
Arduino Lint en modo estricto.

### Envío de cambios

1. Creá una rama descriptiva.
2. Mantené los commits enfocados y con mensajes claros.
3. Confirmá que las verificaciones locales pasen.
4. Abrí un pull request explicando el problema, la solución y el hardware
   probado.

Al contribuir aceptás que tu trabajo se distribuya bajo la Licencia MIT del
proyecto.

---

## English

Thank you for helping improve the controller. Changes must preserve autonomous
operation, non-blocking execution, and compatibility with resource-constrained
boards.

### Before you start

1. Check whether a related issue already exists.
2. For security vulnerabilities, follow [SECURITY.md](SECURITY.md) and do not
   open a public issue.
3. For large changes, describe the use case and hardware involved first.

### Development

- Avoid dynamic memory allocation inside the control loop.
- Do not use `delay()` in continuously executing logic.
- Keep safety protections and travel limits prioritized above tracking commands.
- Document pins, units, ranges, and hardware assumptions.
- Add or update tests whenever the state machine or calculation logic changes.

### Verification

With Arduino CLI available on `PATH`, run in PowerShell:

```powershell
./scripts/verify.ps1
```

The script installs the AVR core and compiles all examples for Arduino Uno and
Mega 2560. Continuous integration also runs the host logic tests and Arduino
Lint in strict mode.

### Submitting changes

1. Create a descriptive branch.
2. Keep commits focused with clear messages.
3. Confirm local verification checks pass.
4. Open a pull request explaining the problem, the solution, and the hardware
   tested.

By contributing, you agree that your work will be distributed under the
project's MIT License.
