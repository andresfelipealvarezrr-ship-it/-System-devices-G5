# SCR-PRE-VEN-002 · Marcado manual con administración

[Caso](../2.4_Casos_de_prueba/PRE-VEN-002.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-002. A-02, administrador con sesión; P-02 activo asociado a U-02 y E-02 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Abrir el panel con A-02. | Se permite consultar el panel. |
| 2 | Localizar P-02 y seleccionar Marcar vencido. | El préstamo aparece vencido sin quedar devuelto. |
| 3 | Consultar el detalle de P-02. | Conserva su beneficiario y equipo. |

**Estado final previsto:** El préstamo queda vencido y no devuelto; conserva su beneficiario y equipo.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
