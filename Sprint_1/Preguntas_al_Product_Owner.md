# Preguntas al Product Owner / instructor

Las siguientes preguntas están pendientes. No se atribuyen respuestas al instructor.

| ID | Historia | Pregunta | Impacto |
|---|---|---|---|
| PA-01 | Todas | ¿Qué versión, URL y mecanismo autorizado permiten preparar, consultar y restablecer datos ficticios? | Sin ambiente las pruebas dependientes no se pueden ejecutar. |
| PA-02 | HU-018 | ¿Cómo simular dos solicitudes para el mismo equipo y observar la lista actualizada? | Escenario de conflicto. |
| PA-03 | HU-018 | La ficha limita el beneficiario en el flujo web, pero indica que el servicio registra al beneficiario indicado sin sustituirlo. ¿Qué validación adicional del servicio, si existe, está especificada? | Contrastar CP-018-02 del aporte de Miguel sin convertir su interpretación en requisito. |
| PA-04 | HU-019 | ¿Cómo preparar un filtro inválido o fallo de servicio y verificar que la consulta no modifica registros? | Casos negativos y trazabilidad. |
| PA-05 | HU-020 | ¿Cómo intentar la devolución repetida, inexistente o sin permisos si la interfaz no ofrece la acción? | Pruebas de rechazo. |
| PA-06 | HU-020 y HU-021 | ¿Quién autoriza el reinicio del servicio de ensayo y cómo se consulta la persistencia? | Comprobaciones RNF-003. |
| PA-07 | HU-021 | ¿Qué mecanismo de prueba usa el cambio genérico público sin inventar rutas o estados? | Separar servicio público y panel protegido. |
| PA-08 | HU-028 | ¿Cómo preparar fallos con y sin identificador y relacionar aviso, respuesta y registro? | Casos de errores y RNF-008. |
| PA-09 | Todas | ¿Qué dispositivos, navegadores, lector de pantalla y zonas horarias se usarán para las condiciones de calidad? | Reproducibilidad y evidencias. |
| PA-10 | Revisión cruzada | El grupo 1 dejó HU-004 fuera de Sprint 1; ¿cómo se registra el alcance de la revisión de esa historia? | La guía indica revisar todas las HU del grupo asignado. |
| PA-11 | HU-021 | ¿Qué intervalo y mecanismo de observación permiten comprobar la ausencia de vencimiento automático? | Una consulta puntual no demuestra todos los momentos posibles. |
