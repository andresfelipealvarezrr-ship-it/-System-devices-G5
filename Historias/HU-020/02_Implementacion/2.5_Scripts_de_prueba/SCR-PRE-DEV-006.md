# SCR-PRE-DEV-006 · Conservar devolución tras reinicio

[Caso PRE-DEV-006](../2.4_Casos_de_prueba/PRE-DEV-006.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-006. S-01 autorizado; P-06 activo; E-06 ocupado; reinicio de servicio de prueba autorizado. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Devolver P-06 y consultar préstamo, historial y equipo. | P-06 queda devuelto con fecha, historial conservado y E-06 disponible. |
| 2 | Registrar los valores observados y reiniciar el servicio de prueba. | El servicio vuelve a estar disponible. |
| 3 | Sin asignar nuevamente E-06, consultar préstamo, historial y equipo. | Se conservan estado devuelto, fecha, historial y disponibilidad. |

**Estado final previsto:** Se conservan estado devuelto, fecha, historial y disponibilidad. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
