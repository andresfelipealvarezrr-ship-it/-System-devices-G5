# SCR-PRE-ERR-003 · Error sin identificador

[Caso](../2.4_Casos_de_prueba/PRE-ERR-003.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-003. Respuesta controlada de fallo sin identificador; ambiente autorizado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Provocar el fallo sin identificador. | El cliente recibe un error sin identificador. |
| 2 | Consultar la notificación. | Se informa el fallo sin inventar un identificador. |

**Estado final previsto:** Se informa el fallo sin inventar un identificador.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
