# SCR-PRE-SOL-002 · Soporte asigna a usuario activo

[Caso](../2.4_Casos_de_prueba/PRE-SOL-002.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-002. S01 es soporte; U02 está activo; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Abrir Pedir préstamo con S01 y elegir U02. | Se identifica U02 como beneficiario. |
| 2 | Seleccionar E01 después de U02 y confirmar. | Se registra un préstamo activo asociado a U02. |
| 3 | Consultar registro y equipo. | Beneficiario U02, fecha registrada y E01 ocupado. |

**Estado final previsto:** Préstamo activo a nombre de U02 con fecha; E01 ocupado.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
