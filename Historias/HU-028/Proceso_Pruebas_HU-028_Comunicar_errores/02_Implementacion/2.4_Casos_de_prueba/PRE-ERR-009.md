# PRE-ERR-009 · Conexión interrumpida

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-009.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · CA-HU-028-07 |
| Escenario | ESC-PRE-ERR-009 |
| Objetivo | Comprobar: conexión interrumpida. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-009: Ambiente autorizado para interrumpir la conexión de prueba sin afectar otros usuarios. |
| Acción | Interrumpir la conexión y realizar una consulta. |
| Resultado esperado | Se informa el fallo real sin simular éxito ni una lista vacía. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
