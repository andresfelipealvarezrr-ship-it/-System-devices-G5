# SCR-PRE-SOL-005 · Equipo inexistente

[Caso](../2.4_Casos_de_prueba/PRE-SOL-005.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-005. Sesión válida; E404 representa un identificador confirmado inexistente.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar confirmar una solicitud para E404 por el mecanismo autorizado. | La solicitud se rechaza e informa el rechazo. |
| 2 | Consultar préstamos y equipos disponibles. | No se crea un préstamo y se actualiza la lista. |

**Estado final previsto:** No se crea un préstamo y se actualiza la lista.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
