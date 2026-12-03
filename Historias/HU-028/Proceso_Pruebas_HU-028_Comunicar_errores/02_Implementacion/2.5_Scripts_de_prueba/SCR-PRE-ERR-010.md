# SCR-PRE-ERR-010 · Servicio indisponible

[Caso](../2.4_Casos_de_prueba/PRE-ERR-010.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-010. Ambiente autorizado para simular indisponibilidad del servicio.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Solicitar la consulta mientras el servicio de ensayo está indisponible. | Se informa el fallo sin inventar datos ni simular una lista vacía. |

**Estado final previsto:** Se informa el fallo sin inventar datos ni simular una lista vacía.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
