# SCR-PRE-DEV-005 · Impedir devolución sin autorización

[Caso PRE-DEV-005](../2.4_Casos_de_prueba/PRE-DEV-005.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-005. P-05 activo y E-05 ocupado; un usuario U-05 y una variante sin sesión, en datos aislados. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Con perfil autorizado consultar el estado inicial. | Préstamo activo y equipo ocupado. |
| 2 | Con U-05 intentar la devolución por la vía autorizada de prueba. | La operación se impide. |
| 3 | Repetir en la variante sin sesión con registros aislados. | La operación se impide. |
| 4 | Con perfil autorizado consultar ambos préstamos y dispositivos. | Se conservan los estados iniciales. |

**Estado final previsto:** Sin perfil autorizado o sin sesión se impide la operación sin modificar el préstamo ni el dispositivo. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
