# PRE-DEV-001 · Devolver un préstamo activo

[Matriz y datos](../../Matriz_y_datos.md) · [Script SCR-PRE-DEV-001](../2.5_Scripts_de_prueba/SCR-PRE-DEV-001.md) · [Ficha HU-020](../../Ficha_original.md)

| Elemento | Descripción |
|---|---|
| Objetivo | Comprobar que una devolución de un préstamo activo registra la fecha, libera el equipo y conserva el historial. |
| Historia y criterio | HU-020 · CA-HU-020-01 |
| Escenario | ESC-PRE-DEV-001 · devolución de préstamo activo |
| Técnica | Funcional, caja negra; partición por estado del préstamo y perfil autorizado |
| Dato | D-001: soporte S-01; persona ficticia Ana Prueba U-01; préstamo P-01 activo; equipo E-01 ocupado por ese préstamo. |
| Precondiciones | Ambiente de ensayo autorizado; S-01 con sesión vigente; P-01 asociado a U-01 y E-01, sin fecha de devolución. |
| Acción | Seleccionar Devolver en P-01. |
| Resultado esperado | P-01 queda devuelto con fecha; E-01 queda disponible; se conserva la información del beneficiario, del equipo y la asignación en el historial. |
| Estado | Diseño pendiente de revisión; no ejecutado. |

La forma de crear y consultar los registros y la URL del ambiente están pendientes de confirmar con el instructor. Las etiquetas son ficticias, no valores de una base real. Sin acceso para comprobar los estados, una eventual ejecución quedaría bloqueada.
