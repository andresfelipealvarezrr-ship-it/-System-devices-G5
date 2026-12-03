# SCR-PRE-SOL-007 · Beneficiario inexistente

[Caso](../2.4_Casos_de_prueba/PRE-SOL-007.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-007. S01 autenticado; E01 disponible; U404 no existe.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar confirmar para U404 y E01 por mecanismo autorizado. | Se rechaza la solicitud. |
| 2 | Consultar E01 y sus préstamos. | No se crea asignación y E01 permanece disponible. |

**Estado final previsto:** No se crea asignación y E01 permanece disponible.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
