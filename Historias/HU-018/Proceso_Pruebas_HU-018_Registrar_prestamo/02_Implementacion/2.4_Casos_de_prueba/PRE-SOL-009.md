# PRE-SOL-009 · Usuario intenta solicitar para otra persona por la web

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-009.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · CA-HU-018-04 |
| Escenario | ESC-PRE-SOL-009 |
| Objetivo | Comprobar: usuario intenta solicitar para otra persona por la web. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-009: U01 con rol usuario y sesión válida; U02 activo; E01 disponible. |
| Acción | Abrir el flujo web de solicitud como U01. |
| Resultado esperado | No se crea asignación para U02 y E01 sigue disponible. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
