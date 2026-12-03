# PRE-SOL-016 · Fecha de préstamo en dos zonas

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-016.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · RNF-007 |
| Escenario | ESC-PRE-SOL-016 |
| Objetivo | Comprobar: fecha de préstamo en dos zonas. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-016: Préstamo P01 con instante 2026-12-02T15:00:00Z; acceso al valor del servicio. |
| Acción | Consultar fecha en zona America/Bogota. |
| Resultado esperado | Las fechas de ambas zonas se muestran en español y representan el mismo instante del servicio. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
