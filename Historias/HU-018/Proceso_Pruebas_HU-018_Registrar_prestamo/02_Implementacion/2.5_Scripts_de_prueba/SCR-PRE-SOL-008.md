# SCR-PRE-SOL-008 · Beneficiario inactivo

[Caso](../2.4_Casos_de_prueba/PRE-SOL-008.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-008. S01 autenticado; U03 existe inactivo; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar confirmar para U03 y E01 por mecanismo autorizado. | Se rechaza la solicitud. |
| 2 | Consultar préstamos y E01. | No hay asignación y la disponibilidad no cambia. |

**Estado final previsto:** No hay asignación y la disponibilidad no cambia.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
