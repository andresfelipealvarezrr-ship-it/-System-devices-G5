# SCR-PRE-SOL-016 · Fecha de préstamo en dos zonas

[Caso](../2.4_Casos_de_prueba/PRE-SOL-016.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-016. Préstamo P01 con instante 2026-12-02T15:00:00Z; acceso al valor del servicio.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar fecha en zona America/Bogota. | Se representa en español el 2 de diciembre de 2026 a las 10:00. |
| 2 | Consultar fecha en zona Europe/Madrid. | Se representa en español el 2 de diciembre de 2026 a las 16:00. |
| 3 | Comparar ambas representaciones con el servicio. | Las dos corresponden al mismo instante registrado. |

**Estado final previsto:** Las fechas de ambas zonas se muestran en español y representan el mismo instante del servicio.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
