# PRE-ERR-011 · Contraseña fuera del error

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-011.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · RNF-001 |
| Escenario | ESC-PRE-ERR-011 |
| Objetivo | Comprobar: contraseña fuera del error. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-011: Contraseña exclusivamente ficticia Faro2026Luz; rechazo de ensayo controlado. |
| Acción | Provocar el rechazo y observar el aviso y respuesta visible. |
| Resultado esperado | No aparece la contraseña ficticia ni detalles secretos en el mensaje o respuesta visible. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
