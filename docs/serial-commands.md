# Consola serie / Serial Console

[Español](#español) · [English](#english)

---

## Español

El firmware usa 115200 baudios, 8 bits, sin paridad y un bit de parada. Cada
orden termina con `LF`, `CR` o ambos. No distingue mayúsculas de minúsculas.

| Comando | Acción |
| --- | --- |
| `HELP` o `?` | Lista resumida de órdenes |
| `STATUS` | Estado, ángulos, luz, errores y seguridad |
| `AUTO` | Habilita el seguimiento automático |
| `PARK` | Lleva ambos ejes a la posición de estacionamiento |
| `STOW` | Lleva ambos ejes a la posición de resguardo |
| `STOP` | Mantiene la posición actual |
| `MOVE <az> <el>` | Fija un objetivo manual en grados |
| `RESET` | Borra fallas si ya no existe una condición insegura |
| `VERSION` | Informa la versión instalada |

Ejemplo:

```text
> MOVE 105 42
OK objetivo manual aceptado
> STATUS
MODE=MANUAL STATE=MANUAL FAULTS=0x0 AZ=96.4/105.0 EL=35.8/42.0 LIGHT=638 ERR=1,-2 WIND=0 ESTOP=0
```

`AZ` y `EL` muestran `posición/objetivo`. La posición es una estimación del
ángulo ordenado al servo; no es una medición física salvo que el driver de eje
usado implemente realimentación.

### Códigos de falla

`FAULTS` es una máscara hexadecimal:

| Bit | Hex | Significado |
| --- | --- | --- |
| 0 | `0x01` | Configuración inválida |
| 1 | `0x02` | Error al leer el sensor de luz |
| 2 | `0x04` | Parada de emergencia |
| 3 | `0x08` | Finales mínimo y máximo activos a la vez |
| 4 | `0x10` | No se pudo iniciar un eje |
| 5 | `0x20` | Error en las entradas de seguridad |

Las fallas detienen el seguimiento. `RESET` sólo se acepta cuando las entradas
de emergencia y límites vuelven a un estado coherente; después el controlador
queda detenido y requiere `AUTO`, `PARK`, `STOW` o `MOVE`.

---

## English

The firmware uses 115200 baud, 8 data bits, no parity, and 1 stop bit (8N1).
Each command is terminated with `LF`, `CR`, or both. Commands are
case-insensitive.

| Command | Action |
| --- | --- |
| `HELP` or `?` | Short command summary |
| `STATUS` | State, angles, light, errors, and safety flags |
| `AUTO` | Enable automatic tracking |
| `PARK` | Move both axes to the park position |
| `STOW` | Move both axes to the wind-stow position |
| `STOP` | Hold current position |
| `MOVE <az> <el>` | Set a manual target in degrees |
| `RESET` | Clear faults once unsafe conditions are gone |
| `VERSION` | Report installed firmware version |

Example:

```text
> MOVE 105 42
OK objetivo manual aceptado
> STATUS
MODE=MANUAL STATE=MANUAL FAULTS=0x0 AZ=96.4/105.0 EL=35.8/42.0 LIGHT=638 ERR=1,-2 WIND=0 ESTOP=0
```

`AZ` and `EL` report `position/target`. Position is the estimated commanded
servo angle, not a physical measurement unless the active axis driver provides
feedback.

### Fault codes

`FAULTS` is a hexadecimal bitmask:

| Bit | Hex | Meaning |
| --- | --- | --- |
| 0 | `0x01` | Invalid configuration |
| 1 | `0x02` | Light sensor read error |
| 2 | `0x04` | Emergency stop |
| 3 | `0x08` | Minimum and maximum limit switches active simultaneously |
| 4 | `0x10` | Axis initialization failed |
| 5 | `0x20` | Safety input read error |

Faults halt tracking. `RESET` is accepted only once emergency-stop and
limit-switch inputs return to a coherent state; afterward the controller stays
stopped and requires `AUTO`, `PARK`, `STOW`, or `MOVE`.
