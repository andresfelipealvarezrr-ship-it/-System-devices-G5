# Matriz de trazabilidad y datos · HU-020

| Criterio | Escenario | Caso | Datos | Script |
|---|---|---|---|---|
| CA-HU-020-01 | ESC-PRE-DEV-001 | PRE-DEV-001 | D-001 | SCR-PRE-DEV-001 |
| CA-HU-020-02 | ESC-PRE-DEV-002 | PRE-DEV-002 | D-002 | SCR-PRE-DEV-002 |
| CA-HU-020-03 | ESC-PRE-DEV-003 | PRE-DEV-003 | D-003 | SCR-PRE-DEV-003 |
| CA-HU-020-04 | ESC-PRE-DEV-004 | PRE-DEV-004 | D-004 | SCR-PRE-DEV-004 |
| CA-HU-020-05 | ESC-PRE-DEV-005 | PRE-DEV-005 | D-005 | SCR-PRE-DEV-005 |
| CA-HU-020-06 | ESC-PRE-DEV-006 | PRE-DEV-006 | D-006 | SCR-PRE-DEV-006 |

Los casos y scripts están en [Casos_y_scripts.md](Casos_y_scripts.md). El diseño cubre los seis criterios a nivel preliminar; revisión y ejecución pendientes. Las condiciones de calidad adicionales del plan requieren desarrollarse y revisarse.

## Datos ficticios
Todos son registros aislados de prueba. Las identificaciones son etiquetas de ensayo; no implican un formato de ID real. La forma exacta de creación queda por confirmar.

| Dato | Estado inicial |
|---|---|
| D-001 | Cuenta de soporte S-01; usuario U-01; préstamo P-01 activo, dispositivo E-01 ocupado por P-01; historial conserva asignación. |
| D-002 | Cuenta de administrador A-01; préstamo P-02 vencido de U-02, E-02 ocupado por P-02. |
| D-003 | S-01; P-03 ya devuelto, fecha de devolución conocida F-03 y datos de U-03/E-03 guardados. Registrar estado inicial del equipo sin asumir que sigue libre. |
| D-004 | S-01; identificador P-404 confirmado como inexistente; préstamo P-04 y dispositivo E-04 existentes como referencia de no modificación. |
| D-005 | Cuenta U-05 con rol usuario y sesión vigente; P-05 activo, E-05 ocupado. Variante sin sesión: estado inicial equivalente aislado. |
| D-006 | S-01; P-06 activo, E-06 ocupado, U-06; no realizar nuevas asignaciones tras la devolución. |

No usar información personal real ni credenciales reales en este repositorio.
