# Flujo metodológico del proceso de pruebas

El trabajo de cada historia se organiza en cuatro fases. La preparación define qué probar; la implementación prepara procedimientos y datos; la ejecución registra resultados; y la evaluación consolida cobertura e incidencias.

```mermaid
flowchart LR
    P["01 Preparación<br/>Análisis, escenarios,<br/>casos y trazabilidad"] --> I["02 Implementación<br/>Procedimientos,<br/>datos y ambiente"]
    I --> E["03 Ejecución<br/>Resultados, evidencias<br/>y defectos"]
    E --> V["04 Evaluación<br/>Cobertura, riesgos<br/>e informe"]
    V -. "ajustes si hay defectos" .-> P
```

## 01_Preparacion

1. Revisar actores, objetivo, dependencias, reglas y condiciones de calidad.
2. Desglosar los criterios de aceptación y las condiciones de cada escenario.
3. Identificar flujos principales, alternos, errores, límites y permisos.
4. Diseñar casos con precondiciones, datos, pasos y resultados esperados.
5. Relacionar requisitos, criterios, escenarios y casos en la matriz de trazabilidad.
6. Definir ambiente, datos, riesgos y preguntas pendientes.
7. Solicitar revisión por pares y registrar observaciones.

**Salida:** historia analizada, escenarios y casos documentados, matriz de trazabilidad y datos requeridos. HU-018 y HU-019 ya tienen estos artefactos en `01_Preparacion`.

## 02_Implementacion

Preparar procedimientos manuales o automatizados, datos de prueba, cuentas por rol y configuración del ambiente. Verificar que cada procedimiento corresponda a su caso y conserve el resultado esperado.

**Salida:** procedimientos y datos revisados, versión y ambiente identificados.

## 03_Ejecucion

Ejecutar los pasos de cada caso y comparar el resultado real con el esperado. Registrar versión, ambiente, fecha, responsable, estado (`Aprobado`, `Fallido` o `Bloqueado`), evidencia y defectos reproducibles. Repetir las pruebas afectadas después de una corrección.

**Salida:** registro de ejecución, evidencias y defectos asociados.

## 04_Evaluacion

Consolidar casos aprobados, fallidos y bloqueados; revisar la cobertura de criterios; analizar defectos abiertos y riesgos residuales; preparar el informe y la conclusión de la ronda.

**Salida:** informe de resultados, pendientes y conclusión de pruebas.

## Ciclo de trabajo

El equipo puede organizar las fases dentro de un sprint, asignar responsables por historia y hacer revisión entre pares. Si la ejecución detecta defectos o criterios sin cubrir, se actualiza la preparación y se vuelven a ejecutar los casos afectados cuando esté disponible la corrección.
