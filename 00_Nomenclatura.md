# Nomenclatura de artefactos

Esta guía mantiene nombres consistentes para que cada evidencia se pueda localizar y relacionar con su historia y fase.

## Carpetas del proceso

Usar el número de fase y el nombre exactamente así:

| Fase | Carpeta | Contenido esperado |
|---|---|---|
| 00 | Raíz | Flujo metodológico, nomenclatura y README del repositorio. |
| 01 | `01_Preparacion` | Análisis de HU, escenarios, casos, trazabilidad, datos, riesgos y revisión por pares. |
| 02 | `02_Implementacion` | Procedimientos, scripts o apoyos, datos y configuración del ambiente. |
| 03 | `03_Ejecucion` | Registro de ejecución, evidencias y defectos. |
| 04 | `04_Evaluacion` | Informe de resultados, cobertura y riesgos residuales. |

## Archivos de la raíz

- `00_Flujo_metodologico.md`: explica las cuatro fases.
- `00_Flujo_metodologico.png`: versión raster del diagrama.
- `00_Flujo_metodologico.svg`: versión vectorial del diagrama.
- `00_Nomenclatura.md`: convenciones para nombres y organización.
- `README.md`: portada del repositorio, mapa de carpetas y estado del trabajo.

Se usa `00_` con dos ceros como prefijo numérico. No mezclar la letra `O` con el número `0` en estos nombres.

## Historias y casos de prueba

- Nombrar cada documento de historia con `HU-<número>-<resumen-en-minúsculas>.md`, por ejemplo `HU-018-registrar-prestamo.md`.
- Identificar escenarios como `E18-01`, `E19-01`, usando el número de la historia.
- Identificar casos como `CP-018-01` y `CP-019-01`.
- Relacionar cada caso con su criterio de aceptación y registrar precondiciones, pasos y resultado esperado.

## Ejecución y evidencias

Al ejecutar, asociar cada evidencia con el identificador del caso. Registrar fecha, ambiente, versión, resultado y defecto relacionado cuando aplique. No usar datos personales reales en los ejemplos de prueba.
