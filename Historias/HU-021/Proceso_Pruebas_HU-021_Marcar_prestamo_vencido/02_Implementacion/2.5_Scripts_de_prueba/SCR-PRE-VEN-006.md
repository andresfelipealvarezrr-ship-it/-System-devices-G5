# SCR-PRE-VEN-006 · Sin cálculo automático de vencimiento

[Caso](../2.4_Casos_de_prueba/PRE-VEN-006.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-006. S-06 con sesión; P-06 activo sin acción manual ejecutada y E-06 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-06 sin ejecutar Marcar vencido. | El préstamo permanece activo. |
| 2 | Observar datos de fecha y estado disponibles. | El sistema no calcula ni aplica automáticamente una fecha de vencimiento. |

**Estado final previsto:** El sistema no calcula ni aplica automáticamente una fecha de vencimiento.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.

**Límite de observación:** una consulta puntual no prueba la ausencia de vencimiento automático en todos los momentos. El intervalo y la forma de observación deben acordarse con el instructor (PA-11).
