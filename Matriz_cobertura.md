# HU-018 · Matriz de cobertura propuesta

Responsable del aporte: Luis Miguel Montalvo. Fuente de requisitos: [ficha original](Ficha_original.md). Los casos se diseñaron en [HU-018 Registrar un préstamo](../../01_Preparacion/HU-018-registrar-prestamo.md).

**Estado:** diseño documental, pendiente de revisión y ejecución. Esta matriz vincula criterios de aceptación y requisitos de calidad con casos concretos; no representa resultados observados.

| Requisito | Casos relacionados | Cobertura esperada |
|---|---|---|
| CA-HU-018-01 · Solicitud propia | CP-018-01 | Préstamo activo a nombre del usuario, fecha registrada y equipo ocupado. |
| CA-HU-018-02 · Asignación por soporte o administración | CP-018-03, CP-018-04 | El préstamo conserva como beneficiario a la persona elegida por soporte o administración. |
| CA-HU-018-03 · Equipo ocupado, inexistente o en conflicto | CP-018-05, CP-018-06, CP-018-07 | Rechazo sin préstamo duplicado y sin afectar otros equipos. |
| CA-HU-018-04 · Beneficiario no permitido | CP-018-08, CP-018-09, CP-018-10 | Rechazo para identidad inválida, inactiva o ajena al alcance del rol. |
| CA-HU-018-05 · Sesión inválida | CP-018-11 | Rechazo sin crear préstamo ni ocupar el equipo. |
| CA-HU-018-06 · Filtro local | CP-018-12 | El filtro trabaja sobre el conjunto cargado sin petición por cada cambio. |
| CA-HU-018-07 · Límite de creación | CP-018-13 | La solicitud adicional al límite se rechaza sin crear préstamo. |
| RNF-002 · Sesión y permisos | CP-018-02, CP-018-08–11 | La autorización se verifica en la operación de registro. |
| RNF-003 · Persistencia y atomicidad | CP-018-01, CP-018-05–08, CP-018-14 | Préstamo y ocupación del equipo se conservan como un resultado coherente. |
| RNF-004/RNF-005 · Accesibilidad y uso adaptable | CP-018-15 | Flujo comprobable por teclado y en vistas de escritorio y móvil. |
| RNF-006 · Frecuencia | CP-018-13 | Se verifica el límite de diez solicitudes por minuto y el rechazo de la siguiente. |
| RNF-007 · Fecha y hora | CP-018-01, CP-018-14 | La presentación usa español y hora local, manteniendo el instante almacenado. |
| Restricciones 28–30 · Alcance y concurrencia | CP-018-02, CP-018-07, CP-018-10 | El usuario no asigna a terceros y no se generan dos préstamos vigentes para el mismo equipo. |

## Registro de ejecución

| Caso | Estado inicial | Resultado observado | Evidencia | Defecto |
|---|---|---|---|---|
| CP-018-01 a CP-018-15 | Pendiente | Sin ejecutar | Por registrar en ambiente | Por registrar si aplica |

Para cada caso se debe registrar por separado versión/build, ambiente, fecha y zona horaria, ejecutor, estado (`Aprobado`, `Fallido` o `Bloqueado`), enlace a evidencia y defecto asociado. No marcar como aprobado solo por coincidir con el resultado esperado en el diseño.
