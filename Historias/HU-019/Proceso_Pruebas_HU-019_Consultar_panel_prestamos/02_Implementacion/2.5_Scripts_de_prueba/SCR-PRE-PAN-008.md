# SCR-PRE-PAN-008 · Conservar filtros al recargar

[Caso](../2.4_Casos_de_prueba/PRE-PAN-008.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-PAN-008. S01; aplicar filtro activo con P01 como coincidencia.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Guardar el enlace resultante y recargar. | Los controles y resultados recuperan el filtro activo. |
| 2 | Abrir el enlace guardado con el permiso vigente. | Se recupera el mismo filtro y resultado. |
| 3 | Navegar a otra pantalla y volver con Atrás. | Se recuperan filtro y resultados de la dirección. |

**Estado final previsto:** Se recuperan filtro y resultados de la dirección.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
