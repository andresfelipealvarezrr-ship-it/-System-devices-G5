# PRE-SOL-012 · Límite de once solicitudes

[Matriz](../2.2_Matriz_de_trazabilidad.md) · [Datos](../2.3_Datos_de_prueba.md) · [Script](../2.5_Scripts_de_prueba/SCR-PRE-SOL-012.md)

| Campo | Contenido |
|---|---|
| Historia y criterio | HU-018 · CA-HU-018-07; RNF-006 |
| Escenario | ESC-PRE-SOL-012 |
| Objetivo | Comprobar: límite de once solicitudes. |
| Tipo y técnica | Caja negra; partición por estado, rol, entrada o condición de calidad según escenario. |
| Datos y precondiciones | D-SOL-012: Sesión válida; once equipos disponibles; once beneficiarios permitidos o solicitudes válidas; contador aislado. |
| Acción | Dentro del mismo minuto enviar diez solicitudes que cumplan las demás validaciones. |
| Resultado esperado | No se crea un préstamo por el intento adicional. |
| Estado | Borrador para revisión; no ejecutado. |

La preparación de registros y los mecanismos de ensayo se deben confirmar. No se inventa una URL ni un código de respuesta.
