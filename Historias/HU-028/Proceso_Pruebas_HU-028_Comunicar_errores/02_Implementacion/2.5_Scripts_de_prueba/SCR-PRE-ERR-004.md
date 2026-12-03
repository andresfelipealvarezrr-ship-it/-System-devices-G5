# SCR-PRE-ERR-004 · Diferenciar falta de permiso

[Caso](../2.4_Casos_de_prueba/PRE-ERR-004.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-004. Sesión vigente de rol usuario; operación restringida de ensayo.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar la operación restringida. | El aviso comunica falta de permiso y no la presenta como sesión inválida. |

**Estado final previsto:** El aviso comunica falta de permiso y no la presenta como sesión inválida.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
