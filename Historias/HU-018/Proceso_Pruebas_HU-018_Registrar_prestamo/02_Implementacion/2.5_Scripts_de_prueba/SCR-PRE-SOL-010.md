# SCR-PRE-SOL-010 · Sesión inválida

[Caso](../2.4_Casos_de_prueba/PRE-SOL-010.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-010. Sesión caducada o ausente; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar registrar préstamo por un medio de ensayo autorizado. | La operación se rechaza. |
| 2 | Consultar préstamos del equipo. | No se creó préstamo adicional. |

**Estado final previsto:** No se creó préstamo adicional.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
