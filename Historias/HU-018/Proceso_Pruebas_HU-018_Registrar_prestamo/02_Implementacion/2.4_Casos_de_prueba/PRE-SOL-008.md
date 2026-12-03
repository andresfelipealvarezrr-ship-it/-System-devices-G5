# PRE-SOL-008 · Beneficiario inactivo

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-008.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · CA-HU-018-04 |
| Escenario | ESC-PRE-SOL-008 |
| Objetivo | Comprobar: beneficiario inactivo. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-008: S01 autenticado; U03 existe inactivo; E01 disponible. |
| Acción | Intentar confirmar para U03 y E01 por mecanismo autorizado. |
| Resultado esperado | No hay asignación y la disponibilidad no cambia. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
