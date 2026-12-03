# SCR-PRE-SOL-003 · Administrador asigna a usuario activo

[Caso](../2.4_Casos_de_prueba/PRE-SOL-003.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-003. A01 es administrador; U02 activo; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Con A01 elegir U02 y después E01. | Se identifica a U02 como beneficiario y a E01 como equipo. |
| 2 | Confirmar la solicitud. | Préstamo activo asociado a U02 con fecha. |
| 3 | Consultar inventario. | E01 está ocupado. |

**Estado final previsto:** Préstamo activo a nombre de U02 con fecha; E01 ocupado.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
