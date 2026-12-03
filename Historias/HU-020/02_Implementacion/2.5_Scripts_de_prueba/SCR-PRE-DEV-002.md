# SCR-PRE-DEV-002 · Devolver un préstamo vencido

[Caso PRE-DEV-002](../2.4_Casos_de_prueba/PRE-DEV-002.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-002. A-01 con sesión autorizada; P-02 vencido y E-02 ocupado. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Abrir el panel y localizar P-02. | P-02 aparece vencido y asociado a E-02. |
| 2 | Seleccionar Devolver para P-02. | Se procesa la operación para ese préstamo. |
| 3 | Consultar P-02. | P-02 queda devuelto y registra fecha de devolución. |
| 4 | Consultar E-02 antes de una nueva asignación. | E-02 está disponible. |

**Estado final previsto:** El préstamo queda devuelto con fecha y el equipo vuelve a estar disponible. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
