# PRE-ERR-005 · Diferenciar sesión inválida

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-005.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · CA-HU-028-04 |
| Escenario | ESC-PRE-ERR-005 |
| Objetivo | Comprobar: diferenciar sesión inválida. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-005: Sesión caducada o ausente; operación protegida de ensayo. |
| Acción | Intentar la operación protegida. |
| Resultado esperado | El aviso comunica el problema de sesión, diferenciándolo de falta de permiso. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
