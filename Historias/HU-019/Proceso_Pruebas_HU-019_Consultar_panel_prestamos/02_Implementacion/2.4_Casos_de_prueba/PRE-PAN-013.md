# PRE-PAN-013 · Fallo de consulta

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-PAN-013.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-019 · CA-HU-019-06 |
| Escenario | ESC-PRE-PAN-013 |
| Objetivo | Comprobar: fallo de consulta. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-PAN-013: S01; mecanismo autorizado para simular fallo del servicio pendiente de confirmar. |
| Acción | Solicitar el panel durante el fallo controlado. |
| Resultado esperado | Se informa el fallo y no se muestran préstamos inventados ni una lista vacía como éxito. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
