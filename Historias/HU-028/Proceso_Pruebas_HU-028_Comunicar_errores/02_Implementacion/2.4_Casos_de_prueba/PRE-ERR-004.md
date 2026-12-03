# PRE-ERR-004 · Diferenciar falta de permiso

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-004.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · CA-HU-028-04 |
| Escenario | ESC-PRE-ERR-004 |
| Objetivo | Comprobar: diferenciar falta de permiso. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-004: Sesión vigente de rol usuario; operación restringida de ensayo. |
| Acción | Intentar la operación restringida. |
| Resultado esperado | El aviso comunica falta de permiso y no la presenta como sesión inválida. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
