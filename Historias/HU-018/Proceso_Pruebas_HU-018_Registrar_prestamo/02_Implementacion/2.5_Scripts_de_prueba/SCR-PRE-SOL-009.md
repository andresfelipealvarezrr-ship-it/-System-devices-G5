# SCR-PRE-SOL-009 · Usuario intenta solicitar para otra persona por la web

[Caso](../2.4_Casos_de_prueba/PRE-SOL-009.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-009. U01 con rol usuario y sesión válida; U02 activo; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Abrir el flujo web de solicitud como U01. | El flujo limita la solicitud al propio usuario. |
| 2 | Intentar elegir U02 como beneficiario en el flujo web. | No permite solicitar para U02. |
| 3 | Consultar E01. | No se crea asignación para U02 y E01 sigue disponible. |

**Estado final previsto:** No se crea asignación para U02 y E01 sigue disponible.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
