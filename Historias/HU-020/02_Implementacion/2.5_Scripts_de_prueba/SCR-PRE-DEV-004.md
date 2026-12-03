# SCR-PRE-DEV-004 · Rechazar un préstamo inexistente

[Caso PRE-DEV-004](../2.4_Casos_de_prueba/PRE-DEV-004.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-004. S-01 autorizado; P-404 inexistente; P-04 y E-04 existentes como control. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-04 y E-04 y registrar sus estados. | P-04 está activo y E-04 ocupado. |
| 2 | Intentar devolver P-404 mediante el mecanismo autorizado. | Se rechaza la operación. |
| 3 | Consultar nuevamente P-04 y E-04. | No se modifican el préstamo de control ni la disponibilidad del equipo. |

**Estado final previsto:** No se modifican el préstamo de control ni la disponibilidad del equipo. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
