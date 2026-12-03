# SCR-PRE-ERR-009 · Conexión interrumpida

[Caso](../2.4_Casos_de_prueba/PRE-ERR-009.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-009. Ambiente autorizado para interrumpir la conexión de prueba sin afectar otros usuarios.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Interrumpir la conexión y realizar una consulta. | Se informa el fallo real sin simular éxito ni una lista vacía. |

**Estado final previsto:** Se informa el fallo real sin simular éxito ni una lista vacía.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
