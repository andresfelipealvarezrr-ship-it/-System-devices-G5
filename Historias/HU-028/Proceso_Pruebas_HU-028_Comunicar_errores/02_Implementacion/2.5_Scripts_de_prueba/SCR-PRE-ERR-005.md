# SCR-PRE-ERR-005 · Diferenciar sesión inválida

[Caso](../2.4_Casos_de_prueba/PRE-ERR-005.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-005. Sesión caducada o ausente; operación protegida de ensayo.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Intentar la operación protegida. | El aviso comunica el problema de sesión, diferenciándolo de falta de permiso. |

**Estado final previsto:** El aviso comunica el problema de sesión, diferenciándolo de falta de permiso.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
