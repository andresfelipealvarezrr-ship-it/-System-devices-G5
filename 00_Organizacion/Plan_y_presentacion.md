# Grupo 5 · Organización del trabajo y presentación

Plan para un equipo de dos integrantes. Este documento propone responsabilidades y actividades; no afirma que haya ocurrido una revisión, aprobación o ejecución antes de que quede registrada en GitHub.

## Integrantes y revisión

| Integrante | Responsabilidad en esta entrega |
|---|---|
| Luis Miguel Montalvo (`miguel-montalvo1991`) | Responsable de HU-018: preparar su análisis, casos y trazabilidad; mantener la estructura común del proceso. |
| Andrés Felipe Álvarez (`andresfelipealvarezrr-ship-it`) | Responsable de HU-019 y revisor par de HU-018: revisar el pull request, dejar observaciones y aprobarlo solo si considera que cumple lo acordado. |

La revisión debe ser independiente. La solicitud de revisión no equivale a aprobación; el estado válido será el que aparezca en GitHub.

## Alcance

Esta entrega organiza el proceso de pruebas y prepara el diseño documental de HU-018 Registrar un préstamo y HU-019 Consultar el panel de préstamos. Las fichas originales y matrices iniciales están en `Historias/HU-018` y `Historias/HU-019`; los diseños derivados se guardan en `01_Preparacion`.

Quedan fuera de esta entrega la ejecución contra una aplicación, las capturas de resultados reales y la evaluación de una corrida. El repositorio no contiene la aplicación ni un ambiente desplegado. Por eso, los casos conservan el estado pendiente de ejecución.

## Reparto de trabajo propuesto

| Actividad | Responsable | Revisión |
|---|---|---|
| Flujo metodológico, nomenclatura, portada y estructura de carpetas | Luis Miguel Montalvo | Andrés Felipe Álvarez |
| Diseño y trazabilidad HU-018 | Luis Miguel Montalvo | Andrés Felipe Álvarez |
| Diseño y trazabilidad HU-019 | Andrés Felipe Álvarez | Luis Miguel Montalvo |
| Confirmación de criterios y aceptación del reparto | Ambos integrantes | Acuerdo en el PR o en la planificación del equipo |

Este reparto aplica al conjunto documental de este pull request. Las historias adicionales del repositorio conservan su propio seguimiento y sus PR existentes.

## Riesgos iniciales

| Riesgo | Impacto | Acción de tratamiento |
|---|---|---|
| Registrar dos préstamos vigentes para el mismo equipo o asignar un beneficiario no permitido (HU-018). | Alto | Trazar conflictos, permisos y validación al confirmar hacia casos negativos. |
| Exponer el panel a un rol no autorizado o mostrar filtros/resultados incoherentes (HU-019). | Alto | Cubrir acceso por rol, filtros, URL, consistencia y fallos de consulta. |
| No disponer de aplicación, cuentas y datos del ambiente. | Impide ejecutar y recoger evidencia real. | Mantener los casos como pendientes y documentar los recursos requeridos antes de iniciar ejecución. |

## Criterios de preparación y terminado

**Preparado para revisar:** fichas fuente disponibles; criterios y dependencias identificados; escenarios y casos enlazados con criterios; datos ficticios y riesgos descritos; dudas que impiden diseñar señaladas.

**Terminado para esta entrega:** estructura y enlaces comprobados; documentos de HU-018 y HU-019 trazables; observaciones del revisor resueltas o registradas; PR revisado. La ejecución y evaluación no forman parte del terminado documental.

## Sprint y tablero

Objetivo propuesto: diseñar y revisar pruebas de préstamos y errores. La capacidad real, horas de cada persona, estimaciones, selección final y fechas están pendientes. Crear Project con estados Pendiente, En curso, En revisión, Hecho; enlazar issues y asignar responsables reales. No marcar Hecho sin cumplir DoD.

## Presentación sugerida · 8 minutos

1. **Luis (2 min):** presentar el propósito, el árbol de carpetas y el flujo de cuatro fases.
2. **Luis (2 min):** explicar HU-018 con el escenario de préstamo propio, conflicto de equipo y vínculo entre criterio y caso.
3. **Andrés (2 min):** explicar HU-019 con permisos, filtros y recuperación de la consulta desde la URL.
4. **Ambos (2 min):** mostrar la trazabilidad, los riesgos, el estado real del PR y qué queda pendiente por falta de ambiente.

Durante la exposición, distinguir el resultado esperado del resultado observado. No presentar pruebas documentadas como pruebas ejecutadas.
