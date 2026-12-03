# PRE-ERR-014 · Relacionar identificador de atención

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-014.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · RNF-008 |
| Escenario | ESC-PRE-ERR-014 |
| Objetivo | Comprobar: relacionar identificador de atención. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-014: Respuesta controlada con identificador AT-001; acceso de lectura autorizado al registro de ensayo. |
| Acción | Provocar el fallo y registrar identificador de respuesta. |
| Resultado esperado | AT-001 permite relacionar respuesta, aviso y atención registrada sin exponer secretos. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
