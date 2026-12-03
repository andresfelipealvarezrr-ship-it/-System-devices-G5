# SCR-PRE-DEV-008 · Comprobar fecha de devolución en dos zonas

[Caso PRE-DEV-008](../2.4_Casos_de_prueba/PRE-DEV-008.md) · [Datos](../../Matriz_y_datos.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-008. P-08 devuelto; instante ficticio del servicio 2026-12-02T15:00:00Z; acceso al valor original y dos zonas. Estado: no ejecutado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar el instante T-08 del servicio de prueba. | T-08 corresponde a 2026-12-02T15:00:00Z. |
| 2 | Consultar P-08 con zona America/Bogota. | La representación está en español y corresponde al 2 de diciembre de 2026 a las 10:00. |
| 3 | Consultar P-08 con zona Europe/Madrid. | La representación está en español y corresponde al 2 de diciembre de 2026 a las 16:00. |
| 4 | Comparar ambas representaciones con T-08. | Representan el mismo instante registrado. |

**Estado final previsto:** Las dos presentaciones en español corresponden a la hora local y representan el mismo instante del servicio. Si no hay acceso al ambiente o al mecanismo autorizado, registrar bloqueo únicamente al intentar ejecutar.
