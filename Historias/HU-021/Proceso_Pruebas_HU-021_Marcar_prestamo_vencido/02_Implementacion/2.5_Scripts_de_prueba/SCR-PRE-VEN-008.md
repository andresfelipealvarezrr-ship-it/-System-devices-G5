# SCR-PRE-VEN-008 · Cambio genérico público sin sesión

[Caso](../2.4_Casos_de_prueba/PRE-VEN-008.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-VEN-008. Navegador o cliente sin sesión; P-08 activo y E-08 ocupado; medio de ensayo autorizado para operación pública.

| Paso | Acción | Resultado esperado |
|---:|---|---|
| 1 | Sin sesión solicitar el marcado de vencido de P-08 por la operación genérica pública. | La operación no exige sesión y marca el préstamo como vencido. |
| 2 | Consultar P-08 y E-08 con mecanismo autorizado. | No se registra devolución y E-08 continúa ocupado. |
| 3 | Sin sesión intentar abrir el panel administrativo. | La operación pública no concede acceso al panel protegido. |

**Estado final previsto:** Sin sesión, el cambio genérico marca vencido sin devolver ni liberar el equipo y no concede acceso al panel.

Estado: no ejecutado. Si falta el ambiente o el mecanismo autorizado para realizar un paso, registrar bloqueo al intentar la ejecución; no inventar evidencias.
