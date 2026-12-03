# SCR-PRE-VEN-003 · Equipo sigue ocupado tras marcar vencido

[Caso](../2.4_Casos_de_prueba/PRE-VEN-003.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-003. S-03 con sesión de soporte; P-03 vencido asociado a U-03 y E-03 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-03 en el panel. | El préstamo está vencido y asociado a E-03. |
| 2 | Consultar E-03 en el inventario. | E-03 continúa no disponible y conserva la asignación a P-03. |

**Estado final previsto:** E-03 continúa no disponible y conserva la asignación a P-03.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
