# Device Systems · Grupo 5

Documentación de análisis y diseño del proceso de pruebas para préstamos y errores (evidencia GA-220501096-05-EV05). El equipo de trabajo para esta actividad está conformado por dos integrantes.

## Historias y seguimiento

| Historia | Ficha fuente | Matriz inicial | Issue | PR de diseño existente |
|---|---|---|---|---|
| HU-018 Registrar préstamo | [Ficha](Historias/HU-018/Ficha_original.md) | [Matriz](Historias/HU-018/Matriz_inicial.md) | [#4](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/issues/4) | [#7](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/pull/7) |
| HU-019 Panel de préstamos | [Ficha](Historias/HU-019/Ficha_original.md) | [Matriz](Historias/HU-019/Matriz_inicial.md) | [#1](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/issues/1) | [#8](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/pull/8) |
| HU-020 Devolución | [Ficha](Historias/HU-020/Ficha_original.md) | [Matriz](Historias/HU-020/Matriz_inicial.md) | [#2](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/issues/2) | [#6](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/pull/6) |
| HU-021 Marcar vencido | [Ficha](Historias/HU-021/Ficha_original.md) | [Matriz](Historias/HU-021/Matriz_inicial.md) | [#5](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/issues/5) | [#9](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/pull/9) |
| HU-028 Errores | [Ficha](Historias/HU-028/Ficha_original.md) | [Matriz](Historias/HU-028/Matriz_inicial.md) | [#3](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/issues/3) | [#10](https://github.com/andresfelipealvarezrr-ship-it/ProyectoProfeNavia/pull/10) |

## Organización del proceso de pruebas

```text
00_Flujo_metodologico.md
00_Flujo_metodologico.png
00_Flujo_metodologico.svg
00_Nomenclatura.md
01_Preparacion/
  plan-pruebas.md
  HU-018-registrar-prestamo.md
  HU-019-panel-prestamos.md
02_Implementacion/README.md
03_Ejecucion/README.md
04_Evaluacion/README.md
```

La [guía metodológica](00_Flujo_metodologico.md), su diagrama ([PNG](00_Flujo_metodologico.png), [SVG](00_Flujo_metodologico.svg)) y la [nomenclatura](00_Nomenclatura.md) describen las cuatro fases. La preparación contiene el plan y los diseños de HU-018 y HU-019.

## Participación de dos integrantes

| Integrante | Participación en esta entrega |
|---|---|
| Luis Miguel Montalvo (`miguel-montalvo1991`) | Responsable de HU-018: análisis, diseño de casos y trazabilidad; preparación de la estructura común. |
| Andrés Felipe Álvarez (`andresfelipealvarezrr-ship-it`) | Responsable de HU-019 y revisor par propuesto para HU-018; la aprobación queda pendiente de su revisión. |

El reparto describe esta entrega. La autoría y los aportes se verifican en los commits y revisiones de GitHub.

## Estado

La preparación y el diseño documental están listos para revisión. No se afirma que las pruebas se hayan ejecutado: este repositorio contiene documentación e historias, pero no la aplicación ni un ambiente de prueba desplegado. Las fases de implementación, ejecución y evaluación se completarán cuando esos recursos estén disponibles.

Las matrices existentes son insumos iniciales; no demuestran cobertura completa. Los casos en `01_Preparacion` siguen pendientes de ejecución. Consulta el [plan de organización y presentación](00_Organizacion/Plan_y_presentacion.md) para el reparto, los riesgos y el alcance propuestos.
