# Ficha original HU-021

Fuente: documento Historias de Usuario Device Systems suministrado en clase. Transcripción de apoyo; contrastar con el documento original.

HU-021 Marcar un préstamo como vencido

Actor principal: Personal de soporte o administrador en la aplicación web.

Prioridad: Alta.

Requisito relacionado: RF-021.

Reglas de negocio: RN-008.

Dependencias: RF-019, RF-020 y RNF-003.

Historia de usuario

Como personal de soporte o administrador en la aplicación web, quiero marcar manualmente un préstamo  como vencido, para distinguir las asignaciones que requieren seguimiento sin registrar una devolución que no  ocurrió.

Descripción

En el panel web, soporte y administración pueden seleccionar Marcar vencido para un préstamo activo. El  préstamo se muestra como vencido, pero su dispositivo continúa ocupado. El cambio genérico de estado  ofrecido por el servicio es una operación pública; esta condición no convierte el panel web en una pantalla  pública ni sustituye la acción específica de devolución.

Precondiciones

33. Préstamo activo existente.

34. Para operar desde la web, sesión vigente de soporte o administrador.

Flujo principal

1. Abrir el panel de préstamos con el perfil autorizado.

2. Identificar el préstamo activo.

3. Seleccionar Marcar vencido.

4. Actualizar el estado del préstamo a vencido.

5. Mostrar el nuevo estado conservando la ocupación del dispositivo.

Criterios de aceptación

CA-HU-021-01 Marcado manual

6. Dado que tengo sesión de soporte o administrador y existe un préstamo activo,

7. Cuando selecciono Marcar vencido,

8. Entonces el préstamo se muestra vencido sin quedar devuelto.

CA-HU-021-02 Dispositivo aún ocupado

9. Dado que un préstamo fue marcado como vencido,

10. Cuando consulto el inventario y el préstamo,

11. Entonces el dispositivo continúa no disponible y conserva su asignación.

CA-HU-021-03 Acción web restringida

12. Dado que tengo rol usuario o no he iniciado sesión,

13. Cuando intento utilizar la acción del panel web para marcar vencido,

14. Entonces no accedo a esa función administrativa del panel.

CA-HU-021-04 Sin vencimiento automático

15. Dado que existe un préstamo activo y no se ha ejecutado el marcado manual, 16. Cuando se consulta su estado,

17. Entonces el sistema no calcula ni aplica automáticamente una fecha de vencimiento.

CA-HU-021-05 Separación de devolución

18. Dado que se solicita un cambio genérico de estado al servicio,

19. Cuando se intenta utilizarlo para registrar una devolución,

20. Entonces no se registra una devolución por ese mecanismo; la devolución se realiza mediante la acción  Devolver de HU-020.

CA-HU-021-06 Cambio genérico público del servicio

21. Dado que identifico el préstamo y accedo a la operación pública de cambio genérico de estado del  servicio,

22. Cuando solicito el marcado de vencido por esa operación,

23. Entonces no se exige una sesión por esa operación pública; el marcado no registra una devolución ni  libera el equipo y no concede acceso al panel web protegido.

Reglas y restricciones

24. El marcado es manual; no introduce cálculo automático de vencimiento.

25. El cambio genérico de estado del servicio mantiene su carácter público.

26. La acción web Marcar vencido pertenece a soporte y administración.

27. Marcar vencido no registra una fecha de devolución ni libera el equipo.

Condiciones de calidad aplicables

28. RNF-003: conservar coherencia entre el estado vencido y la ocupación del dispositivo; guardar los  cambios tras reiniciar el servicio.
