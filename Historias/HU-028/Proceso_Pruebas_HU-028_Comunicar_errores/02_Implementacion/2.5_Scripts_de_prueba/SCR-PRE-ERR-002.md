# SCR-PRE-ERR-002 · Error general con identificador

[Caso](../2.4_Casos_de_prueba/PRE-ERR-002.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-002. Respuesta de error controlada con identificador ficticio AT-001; ambiente autorizado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Provocar la respuesta controlada. | El cliente recibe un error que incluye AT-001. |
| 2 | Consultar la notificación. | El aviso es comprensible e incluye AT-001 sin detalles internos. |

**Estado final previsto:** El aviso es comprensible e incluye AT-001 sin detalles internos.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
