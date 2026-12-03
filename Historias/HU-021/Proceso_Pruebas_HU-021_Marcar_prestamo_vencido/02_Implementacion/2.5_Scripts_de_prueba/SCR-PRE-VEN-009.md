# SCR-PRE-VEN-009 · Persistencia de marcado vencido

[Caso](../2.4_Casos_de_prueba/PRE-VEN-009.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-009. S-09 con sesión de soporte; P-09 activo y E-09 ocupado; reinicio autorizado de servicio de ensayo.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Marcar P-09 como vencido desde el panel. | P-09 queda vencido y E-09 ocupado. |
| 2 | Reiniciar el servicio de prueba usando procedimiento autorizado. | El servicio vuelve a estar disponible. |
| 3 | Consultar P-09 y E-09 tras el reinicio. | P-09 permanece vencido y E-09 ocupado con la misma asignación. |

**Estado final previsto:** P-09 permanece vencido y E-09 ocupado con la misma asignación.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
