# SCR-PRE-DEV-006 · Conservar devolución tras reinicio

[Caso PRE-DEV-006](../2.4_Casos_de_prueba/PRE-DEV-006.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-006. S-01 autorizado; P-06 activo; E-06 ocupado; reinicio de servicio de prueba autorizado. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-06 antes de la devolución. | P-06 está activo y asociado a E-06. |
| 2 | Consultar E-06 en inventario. | E-06 está ocupado. |
| 3 | Registrar la devolución de P-06. | La operación de devolución se registra. |
| 4 | Consultar P-06 y su historial; anotar estado, fecha y vínculos. | P-06 está devuelto, tiene fecha y conserva su historial. |
| 5 | Consultar E-06; anotar su disponibilidad. | E-06 está disponible. |
| 6 | Reiniciar el servicio de pruebas con autorización. | El servicio vuelve a estar disponible. |
| 7 | Consultar P-06 y su historial de nuevo. | Estado, fecha y vínculos coinciden con los anotados. |
| 8 | Consultar E-06 sin asignarlo de nuevo. | Continúa disponible. |

**Estado final previsto:** Se conservan estado devuelto, fecha, historial y disponibilidad. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
