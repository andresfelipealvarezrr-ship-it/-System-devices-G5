# PRE-SOL-007 · Beneficiario inexistente

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-007.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · CA-HU-018-04 |
| Escenario | ESC-PRE-SOL-007 |
| Objetivo | Comprobar: beneficiario inexistente. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-007: S01 autenticado; E01 disponible; U404 no existe. |
| Acción | Intentar confirmar para U404 y E01 por mecanismo autorizado. |
| Resultado esperado | No se crea asignación y E01 permanece disponible. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
