# SCR-PRE-DEV-001 · Devolver un préstamo activo

[Caso PRE-DEV-001](../2.4_Casos_de_prueba/PRE-DEV-001.md) · [Datos D-001](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Estado:** diseño pendiente de revisión; no ejecutado. Preparar D-001 en un ambiente autorizado. El método de creación y consulta es una pregunta abierta; no se inventa una URL ni un procedimiento de acceso.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Iniciar sesión con S-01 y abrir el panel de préstamos. | La persona autorizada puede acceder al panel. |
| 2 | Localizar P-01 y verificar su beneficiario U-01 y su equipo E-01. | P-01 está activo; E-01 está asignado y ocupado; no existe fecha de devolución. |
| 3 | Seleccionar la acción Devolver para P-01. | P-01 se presenta como devuelto; la fecha y la disponibilidad se comprueban en los pasos siguientes. |
| 4 | Consultar nuevamente P-01. | Su estado es devuelto y tiene fecha de devolución registrada. |
| 5 | Consultar el historial de P-01. | Permanecen identificables U-01, E-01 y la asignación. |
| 6 | Consultar E-01 en el inventario antes de una nueva asignación. | E-01 figura disponible. |

**Estado final previsto:** P-01 devuelto con fecha, historial conservado y E-01 disponible. Registrar resultado y evidencia solamente si se realiza una corrida real; si falta el ambiente o no se puede consultar un estado, registrar bloqueo al ejecutarlo.
