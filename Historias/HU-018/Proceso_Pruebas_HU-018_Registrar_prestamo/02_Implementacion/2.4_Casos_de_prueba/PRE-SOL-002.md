# PRE-SOL-002 · Soporte asigna a usuario activo

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-002.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · CA-HU-018-02 |
| Escenario | ESC-PRE-SOL-002 |
| Objetivo | Comprobar: soporte asigna a usuario activo. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-002: S01 es soporte; U02 está activo; E01 disponible. |
| Acción | Abrir Pedir préstamo con S01 y elegir U02. |
| Resultado esperado | Préstamo activo a nombre de U02 con fecha; E01 ocupado. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
