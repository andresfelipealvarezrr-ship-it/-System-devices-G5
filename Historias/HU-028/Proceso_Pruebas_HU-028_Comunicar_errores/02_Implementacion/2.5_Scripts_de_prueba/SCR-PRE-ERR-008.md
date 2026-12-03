# SCR-PRE-ERR-008 · Exceso de solicitudes

[Caso](../2.4_Casos_de_prueba/PRE-ERR-008.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-008. Contador de registro aislado; límite de tres solicitudes por minuto; datos ficticios válidos.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Realizar tres solicitudes dentro del minuto. | Hasta el tercer intento no se rechaza por frecuencia. |
| 2 | Realizar la cuarta dentro del mismo minuto. | El aviso informa exceso de solicitudes, no datos inválidos ni falta de permiso. |

**Estado final previsto:** El aviso informa exceso de solicitudes, no datos inválidos ni falta de permiso.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
