# SCR-PRE-VEN-001 · Marcado manual con soporte

[Caso](../2.4_Casos_de_prueba/PRE-VEN-001.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-001. S-01, soporte con sesión; P-01 activo asociado a U-01 y E-01 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Abrir el panel de préstamos con S-01. | Se permite consultar el panel administrativo. |
| 2 | Localizar P-01 y seleccionar Marcar vencido. | P-01 aparece vencido sin quedar devuelto. |
| 3 | Consultar el detalle de P-01. | Conserva su beneficiario y equipo; no registra devolución. |

**Estado final previsto:** El préstamo queda vencido y no devuelto; conserva su beneficiario y equipo.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
