# PRE-ERR-010 · Servicio indisponible

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-010.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · CA-HU-028-07 |
| Escenario | ESC-PRE-ERR-010 |
| Objetivo | Comprobar: servicio indisponible. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-010: Ambiente autorizado para simular indisponibilidad del servicio. |
| Acción | Solicitar la consulta mientras el servicio de ensayo está indisponible. |
| Resultado esperado | Se informa el fallo sin inventar datos ni simular una lista vacía. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
