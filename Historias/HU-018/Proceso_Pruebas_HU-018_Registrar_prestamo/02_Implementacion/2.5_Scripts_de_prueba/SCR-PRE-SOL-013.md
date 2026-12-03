# SCR-PRE-SOL-013 · Persistencia de préstamo y ocupación

[Caso](../2.4_Casos_de_prueba/PRE-SOL-013.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-013. U01 autenticado; E01 disponible; reinicio de ensayo autorizado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar una solicitud válida para E01. | Préstamo activo y equipo ocupado se registran de forma coherente. |
| 2 | Reiniciar el servicio de ensayo con autorización. | El servicio vuelve a estar disponible. |
| 3 | Consultar préstamo y E01. | Persisten el préstamo activo y la ocupación del equipo. |

**Estado final previsto:** Persisten el préstamo activo y la ocupación del equipo.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
