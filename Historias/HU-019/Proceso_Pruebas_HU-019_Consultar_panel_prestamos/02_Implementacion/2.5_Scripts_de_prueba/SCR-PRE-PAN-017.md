# SCR-PRE-PAN-017 · Fechas en hora local

[Caso](../2.4_Casos_de_prueba/PRE-PAN-017.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-PAN-017. P01 con instante conocido 2026-12-02T15:00:00Z; acceso autorizado al valor original.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Consultar el panel en America/Bogota. | La fecha en español corresponde al 2 de diciembre de 2026 a las 10:00. |
| 2 | Consultar en Europe/Madrid. | La fecha en español corresponde al 2 de diciembre de 2026 a las 16:00 y al mismo instante. |

**Estado final previsto:** Las fechas en español corresponden a la hora local y al mismo instante registrado.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
