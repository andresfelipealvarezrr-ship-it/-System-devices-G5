# PRE-PAN-010 · Rechazo por perfil usuario

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-PAN-010.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-019 · CA-HU-019-04 |
| Escenario | ESC-PRE-PAN-010 |
| Objetivo | Comprobar: rechazo por perfil usuario. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-PAN-010: U01 con sesión de usuario; panel contiene datos ficticios. |
| Acción | Intentar abrir el panel administrativo. |
| Resultado esperado | Se informa acceso no permitido y no se muestran datos restringidos. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
