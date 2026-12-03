# SCR-PRE-DEV-003 · Impedir una segunda devolución

[Caso PRE-DEV-003](../2.4_Casos_de_prueba/PRE-DEV-003.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-003. S-01 autorizado; P-03 devuelto; fecha previa F-03 conocida. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-03 y registrar su fecha y datos previos. | P-03 figura devuelto con F-03 y conserva sus datos. |
| 2 | Intentar devolver de nuevo P-03 mediante el mecanismo autorizado. | Se informa que el préstamo ya fue devuelto. |
| 3 | Consultar otra vez P-03. | La fecha y los datos previos no cambian. |

**Estado final previsto:** Se informa que ya fue devuelto y se conservan la fecha y los datos anteriores. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
