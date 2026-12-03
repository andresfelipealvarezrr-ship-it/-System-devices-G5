# SCR-PRE-PAN-013 · Fallo de consulta

[Caso](../2.4_Casos_de_prueba/PRE-PAN-013.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-PAN-013. S01; mecanismo autorizado para simular fallo del servicio pendiente de confirmar.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Solicitar el panel durante el fallo controlado. | Se informa el fallo y no se muestran préstamos inventados ni una lista vacía como éxito. |

**Estado final previsto:** Se informa el fallo y no se muestran préstamos inventados ni una lista vacía como éxito.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
