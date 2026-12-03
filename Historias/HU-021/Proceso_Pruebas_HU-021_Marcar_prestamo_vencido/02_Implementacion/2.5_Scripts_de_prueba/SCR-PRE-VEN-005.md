# SCR-PRE-VEN-005 · Panel restringido sin sesión

[Caso](../2.4_Casos_de_prueba/PRE-VEN-005.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-005. Navegador sin sesión; P-05 activo y E-05 ocupado.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Sin iniciar sesión intentar abrir el panel administrativo. | No se concede acceso a la función administrativa. |
| 2 | Intentar acceder a la acción web Marcar vencido por el medio permitido de ensayo. | No se permite utilizar la acción del panel. |
| 3 | Consultar P-05 con cuenta autorizada. | Conserva estado activo y E-05 continúa ocupado. |

**Estado final previsto:** Conserva estado activo y E-05 continúa ocupado.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
