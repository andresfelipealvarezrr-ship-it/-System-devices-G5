# Diagnóstico de la evidencia GA-220501096-05-EV05

Revisión de repositorios y guía realizada el 3 de diciembre de 2026. Este documento no sustituye la revisión por pares de cada historia. Las respuestas y acuerdos que no estén documentados se dejan pendientes.

## Estado por historia

| Historia | PR | Estado observado y trabajo pendiente |
|---|---|---|
| HU-018 Registrar préstamo | [#7](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/pull/7) | Matriz propuesta y banco agrupado por criterio. Completar variantes de ocupado/inexistente/conflicto y beneficiarios; RNF aplicables, datos, casos y scripts individuales. |
| HU-019 Panel de préstamos | [#8](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/pull/8) | Matriz propuesta y banco agrupado. Detallar filtros, navegación y rechazos; RNF, datos, casos y scripts individuales. |
| HU-020 Devolución | [#6](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/pull/6) | Banco más desarrollado, matriz y ocho casos con scripts individuales. Afinar pasos, datos y preparación de ambiente; contrastar contra ficha y solicitar revisión. |
| HU-021 Marcar vencido | [#9](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/pull/9) | Matriz propuesta y banco agrupado. Desarrollar variantes y persistencia; conservar distinción entre panel protegido y operación pública. |
| HU-028 Errores | [#10](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/pull/10) | Matriz propuesta y banco agrupado. Separar errores combinados y desarrollar condiciones de calidad aplicables. |

Las cinco PR se consultaron sin revisiones registradas. Los diseños de 018, 019, 021 y 028 están identificados como preliminares. No se puede afirmar cobertura completa solo por relacionar un caso con cada criterio. La ejecución se mantiene en no ejecutado.

## Comparación con grupo 1

En HU-001, el grupo 1 dispone de matriz detallada, datos concretos en Markdown y CSV, y archivos individuales enlazados de casos y scripts; varias preguntas al profesor quedan abiertas. Su PR #14 propone organización y sprint y reconoce enlaces de HU-006 por corregir. No se asume que todas sus PR o diseños estén aprobados: verificar cada una antes de revisar.

## Guía: pendientes por resolver

1. Completar por HU preparación 1.1–1.4, plan, matriz con CA → escenario → dato → caso → script, datos MD/CSV, ambiente, registro de revisión y carpetas de ejecución y evaluación. Cada script debe permitir verificar los pasos.
2. Cubrir los RNF aplicables a cada ficha y separar condiciones que llevan a resultados distintos; no inventar rutas, códigos HTTP, resultados ni aclaraciones del profesor.
3. Completar documentación de equipo y Sprint: ficha, matriz de asignación, riesgos con probabilidad y prioridad, tipos, alcance, DoR, DoD, refinamiento, estimaciones, capacidad y backlog. La [propuesta de organización](Plan_y_presentacion.md) no es un acuerdo celebrado.
4. Crear o enlazar GitHub Project y tareas con responsable, módulo, iteración, esfuerzo y estados. No hay un enlace al Project en el README actual; comprobar si existe antes de crear uno.
5. Identificar autor real de cada HU y una PR propia por historia; las cinco PR actuales aparecen creadas por la cuenta de Andrés. La colaboración no cambia la autoría de commits ya realizados. Cada integrante debe documentar trabajo propio real y una revisión independiente.
6. Grupo 4 revisa al grupo 5; grupo 5 revisa las siete historias del grupo 1. Asignar revisores reales, registrar observaciones y resolución; no afirmar aprobación sin evidencia.
7. Una vez revisadas y aprobadas, integrar PR, actualizar enlaces y exponer una cadena completa y un cambio real de revisión. Si sigue pendiente, informarlo.

## Accesos y exposición

Se confirmó permiso de escritura para miguel-montalvo1991; aceptación de otros colaboradores y acceso del instructor y grupo 4 pendientes de verificar. [Propuesta de reparto y exposición](Plan_y_presentacion.md); [guion HU-020](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/blob/qa/hu-020/Historias/HU-020/Guion_Andres.md).
