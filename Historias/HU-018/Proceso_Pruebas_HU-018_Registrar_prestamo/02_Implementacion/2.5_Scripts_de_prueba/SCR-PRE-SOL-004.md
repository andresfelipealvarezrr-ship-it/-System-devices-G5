# SCR-PRE-SOL-004 · Equipo ya ocupado

[Caso](../2.4_Casos_de_prueba/PRE-SOL-004.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-004. Sesión de U01; E03 ocupado por P03 activo.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar confirmar una solicitud para E03 por el mecanismo de ensayo autorizado. | La solicitud se rechaza e informa el rechazo. |
| 2 | Consultar préstamos y disponibles. | No hay un préstamo adicional y la lista refleja la disponibilidad. |

**Estado final previsto:** No hay un préstamo adicional y la lista refleja la disponibilidad.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
