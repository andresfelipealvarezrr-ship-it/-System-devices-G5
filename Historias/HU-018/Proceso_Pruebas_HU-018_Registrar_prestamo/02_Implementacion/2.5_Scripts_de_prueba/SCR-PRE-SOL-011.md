# SCR-PRE-SOL-011 · Filtro local de dispositivos

[Caso](../2.4_Casos_de_prueba/PRE-SOL-011.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-011. U01 autenticado; lista cargada con E01 portátil y E02 monitor, ambos disponibles; registro de red visible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Abrir disponibles y esperar la consulta inicial. | Se cargan E01 y E02. |
| 2 | Cambiar el filtro local entre portátil y monitor. | La lista filtra solo los equipos ya cargados. |
| 3 | Observar solicitudes de red durante cada cambio. | No se realiza una nueva consulta por cada cambio de filtro. |

**Estado final previsto:** No se realiza una nueva consulta por cada cambio de filtro.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
