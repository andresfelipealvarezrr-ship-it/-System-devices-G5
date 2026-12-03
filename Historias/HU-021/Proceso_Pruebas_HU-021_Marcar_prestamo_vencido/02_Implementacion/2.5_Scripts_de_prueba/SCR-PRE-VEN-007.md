# SCR-PRE-VEN-007 · Cambio genérico no registra devolución

[Caso](../2.4_Casos_de_prueba/PRE-VEN-007.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-007. P-07 activo y E-07 ocupado; medio autorizado de ensayo para operación genérica.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Consultar P-07 y E-07 antes de la operación. | P-07 está activo y E-07 ocupado; sin devolución. |
| 2 | Intentar utilizar el cambio genérico para registrar una devolución. | No se registra la devolución por ese mecanismo. |
| 3 | Consultar el préstamo y su historial de devolución. | No aparece una devolución registrada por el cambio genérico. |

**Estado final previsto:** No aparece una devolución registrada por el cambio genérico.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
