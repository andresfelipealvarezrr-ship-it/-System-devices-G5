# SCR-PRE-SOL-006 · Equipo tomado tras selección

[Caso](../2.4_Casos_de_prueba/PRE-SOL-006.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-006. Dos sesiones válidas; E01 inicialmente disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | En la primera sesión seleccionar E01 sin confirmar. | E01 aparece seleccionado. |
| 2 | En la segunda sesión confirmar una solicitud válida de E01. | Se crea una asignación y E01 queda ocupado. |
| 3 | Confirmar la solicitud pendiente de la primera sesión. | Se rechaza, no se crea una segunda asignación y se actualiza la lista. |

**Estado final previsto:** Se rechaza, no se crea una segunda asignación y se actualiza la lista.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
