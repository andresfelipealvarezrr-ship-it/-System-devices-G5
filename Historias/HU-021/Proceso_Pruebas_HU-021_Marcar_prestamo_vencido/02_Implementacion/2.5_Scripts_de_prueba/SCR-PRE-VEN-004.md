# SCR-PRE-VEN-004 · Panel restringido a rol usuario

[Caso](../2.4_Casos_de_prueba/PRE-VEN-004.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-004. U-04 con rol usuario y sesión vigente; P-04 activo y E-04 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Con U-04 intentar abrir el panel administrativo. | No se concede acceso a la función administrativa. |
| 2 | Intentar acceder a la acción web Marcar vencido por el medio que permita el ambiente. | No se permite utilizar la acción del panel. |
| 3 | Consultar P-04 con una cuenta autorizada. | Conserva su estado activo y E-04 sigue ocupado. |

**Estado final previsto:** Conserva su estado activo y E-04 sigue ocupado.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
