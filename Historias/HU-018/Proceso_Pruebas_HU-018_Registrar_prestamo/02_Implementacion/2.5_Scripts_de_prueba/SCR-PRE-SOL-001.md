# SCR-PRE-SOL-001 · Usuario solicita para sí

[Caso](../2.4_Casos_de_prueba/PRE-SOL-001.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-001. Sesión de U01, rol usuario; E01 disponible.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Abrir Pedir préstamo y elegir U01. | El beneficiario seleccionado es U01. |
| 2 | Seleccionar E01 y confirmar. | Se registra préstamo activo para U01 con fecha. |
| 3 | Consultar préstamo e inventario. | El préstamo conserva U01 y E01; E01 está ocupado. |

**Estado final previsto:** Préstamo activo para U01 con fecha; E01 ocupado.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
