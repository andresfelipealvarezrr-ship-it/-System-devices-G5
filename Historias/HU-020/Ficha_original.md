# Ficha original HU-020

Fuente: documento Historias de Usuario Device Systems suministrado en clase. Transcripción de apoyo; contrastar con el documento original.

HU-020 Registrar la devolución de un dispositivo

Actor principal: Personal de soporte o administrador.

Prioridad: Alta.

Requisito relacionado: RF-020.

Reglas de negocio: RN-005.

Dependencias: RF-002, RF-018, RF-019, RNF-002 y RNF-003.

Historia de usuario

Como personal de soporte o administrador, quiero registrar la devolución de un dispositivo que se encuentra  en préstamo, para dejar constancia de su devolución y habilitarlo para una nueva asignación conservando el  historial del préstamo.

Descripción

La persona autorizada identifica el préstamo y selecciona Devolver. Si existe y aún no fue devuelto, el sistema  registra la fecha de devolución, cambia su estado a devuelto y libera el dispositivo. La información del  beneficiario, del equipo y de la asignación permanece conservada.

Precondiciones

31. Sesión vigente de soporte o administrador.

32. Préstamo existente activo o vencido, todavía no devuelto.

Flujo principal

1. Acceder al panel de préstamos.

2. Identificar el préstamo cuya devolución se desea registrar.

3. Seleccionar Devolver.

4. Verificar los permisos y que el préstamo no haya sido devuelto.

5. Registrar su estado devuelto y la fecha de devolución.

6. Mostrar el dispositivo como disponible y conservar el historial.

Criterios de aceptación

CA-HU-020-01 Devolución de préstamo activo

7. Dado que tengo los permisos necesarios y existe un préstamo activo,

8. Cuando selecciono Devolver,

9. Entonces el préstamo queda devuelto, se registra la fecha, el equipo queda disponible y el historial se  conserva.

CA-HU-020-02 Devolución de préstamo vencido

10. Dado que tengo los permisos necesarios y existe un préstamo vencido,

11. Cuando registro su devolución,

12. Entonces el préstamo queda devuelto con su fecha y el equipo vuelve a estar disponible.

CA-HU-020-03 Devolución repetida

13. Dado que el préstamo ya fue devuelto,

14. Cuando intento devolverlo de nuevo,

15. Entonces se informa que ya fue devuelto y se conservan la fecha y los datos registrados previamente.

CA-HU-020-04 Préstamo inexistente

16. Dado que el préstamo solicitado no existe,

17. Cuando intento registrar su devolución,

18. Entonces se rechaza la operación sin modificar otros préstamos ni la disponibilidad de los dispositivos.

CA-HU-020-05 Permisos insuficientes

19. Dado que no tengo una sesión vigente de soporte o administrador,

20. Cuando intento registrar una devolución,

21. Entonces el sistema impide la operación y no modifica el préstamo ni el dispositivo.

CA-HU-020-06 Conservación de la devolución

22. Dado que una devolución fue registrada correctamente,

23. Cuando consulto nuevamente el préstamo, incluso después de reiniciar el servicio, 24. Entonces se mantienen el estado devuelto, la fecha y el historial; el dispositivo está disponible si no ha  sido asignado en un nuevo préstamo.

Reglas y restricciones

25. Solo la acción Devolver registra una devolución.

26. Un préstamo únicamente puede devolverse una vez.

27. Marcarlo como vencido no equivale a devolverlo y no libera el dispositivo.

28. Una operación rechazada no cambia las fechas ni los datos existentes.

Condiciones de calidad aplicables

29. RNF-002: verificar autorización al ejecutar la operación, no solamente al mostrar el botón. 30. RNF-003: registrar la devolución y liberar el equipo como un único resultado, conservando los datos  después de reiniciar.

31. RNF-005: permitir utilizar la acción y leer su resultado en computador y móvil. 32. RNF-007: mostrar la fecha de devolución en español y hora local sin alterar el instante guardado.

Resultado esperado

La devolución aceptada cierra la asignación, deja constancia de su fecha y libera el equipo sin borrar el  historial.
