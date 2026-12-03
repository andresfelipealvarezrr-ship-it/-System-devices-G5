# PRE-ERR-008 · Exceso de solicitudes

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-ERR-008.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-028 · CA-HU-028-06; RNF-006 |
| Escenario | ESC-PRE-ERR-008 |
| Objetivo | Comprobar: exceso de solicitudes. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-ERR-008: Contador de registro aislado; límite de tres solicitudes por minuto; datos ficticios válidos. |
| Acción | Realizar tres solicitudes dentro del minuto. |
| Resultado esperado | El aviso informa exceso de solicitudes, no datos inválidos ni falta de permiso. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
