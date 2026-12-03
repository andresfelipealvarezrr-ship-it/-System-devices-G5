# SCR-PRE-PAN-006 · Filtro por correo parcial

[Caso](../2.4_Casos_de_prueba/PRE-PAN-006.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-PAN-006. S01; Ana usa ana@dsqa.test y Bruno bruno@dsqa.test; P01 y P02 respectivamente.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Filtrar por la parte ana del correo. | Aparece P01 y se excluye P02. |
| 2 | Consultar los registros. | La consulta no los modifica. |

**Estado final previsto:** La consulta no los modifica.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
