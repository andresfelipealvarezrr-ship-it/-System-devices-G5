# Ficha original HU-018

Fuente: documento Historias de Usuario Device Systems suministrado en clase. Transcripción de apoyo; contrastar con el documento original.

HU-018 Registrar un préstamo

Actor principal: Usuario, personal de soporte o administrador.

Prioridad: Alta.

Requisito relacionado: RF-018.

Reglas de negocio: RN-003 y RN-004.

Dependencias: RF-002, RF-014, RNF-002 y RNF-003.

Historia de usuario

Como usuario, personal de soporte o administrador, quiero solicitar un dispositivo disponible para la persona  beneficiaria permitida por mi perfil, para registrar su asignación y conocer qué equipo queda bajo su  responsabilidad.

Descripción

La solicitud relaciona una persona existente con un dispositivo disponible. En la aplicación web primero se  elige la persona beneficiaria y después el equipo. Un usuario solicita únicamente para sí mismo; soporte y  administración pueden elegir usuarios activos. La disponibilidad se comprueba nuevamente al confirmar y un  préstamo aceptado queda activo, registra su fecha y ocupa el equipo.

Precondiciones

34. Sesión vigente de usuario, soporte o administrador.

35. Persona beneficiaria existente y permitida para el perfil; cuando la elige soporte o administración,  debe estar activa.

36. Dispositivo disponible al confirmar la solicitud.

Flujo principal

1. Abrir Pedir préstamo.

2. Seleccionar la persona beneficiaria permitida por el perfil.

3. Consultar los equipos disponibles y, si es necesario, aplicar el filtro local.

4. Seleccionar el dispositivo y confirmar la solicitud.

5. Comprobar la persona, el equipo y su disponibilidad actual.

6. Registrar el préstamo activo con su fecha y actualizar la disponibilidad del dispositivo. Criterios de aceptación

CA-HU-018-01 Solicitud propia

7. Dado que tengo una sesión con rol usuario y hay un equipo disponible,

8. Cuando solicito y confirmo un préstamo para mí,

9. Entonces se crea un préstamo activo a mi nombre, se registra su fecha y el equipo deja de estar disponible.

CA-HU-018-02 Asignación por soporte o administración

10. Dado que tengo una sesión de soporte o administrador y el beneficiario elegido es un usuario activo, 11. Cuando elijo primero a esa persona, después un equipo disponible y confirmo, 12. Entonces el préstamo queda asociado al beneficiario seleccionado, no necesariamente a quien inició la  sesión.

CA-HU-018-03 Equipo ocupado, inexistente o en conflicto

13. Dado que un equipo está ocupado, no existe o fue tomado después de seleccionarlo, 14. Cuando confirmo la solicitud,

15. Entonces no se crea otro préstamo, se informa el rechazo y se actualiza la lista de equipos disponibles.

CA-HU-018-04 Beneficiario no permitido

16. Dado que la solicitud contiene una persona inexistente o no permitida por el perfil, o que soporte o  administración seleccionó una persona inactiva,

17. Cuando intento confirmar el préstamo,

18. Entonces la solicitud se rechaza sin crear una asignación ni cambiar la disponibilidad de otro equipo.

CA-HU-018-05 Sesión inválida

19. Dado que no tengo una sesión vigente,

20. Cuando intento registrar el préstamo,

21. Entonces la operación se rechaza y no se crea el préstamo.

CA-HU-018-06 Filtro local de disponibles

22. Dado que la lista de equipos disponibles ya fue consultada,

23. Cuando modifico el filtro local de esa lista,

24. Entonces se filtran los equipos cargados sin realizar una nueva consulta por cada cambio.

CA-HU-018-07 Límite de creación

25. Dado que se han alcanzado diez solicitudes de creación de préstamos dentro del mismo minuto, 26. Cuando se presenta una solicitud adicional durante ese minuto,

27. Entonces el servicio rechaza el exceso sin crear un préstamo por esa solicitud.

Reglas y restricciones

28. El rol usuario no puede usar el flujo web para solicitar un equipo para otra persona. 29. El servicio registra al beneficiario indicado en la solicitud autenticada; no lo sustituye automáticamente  por la identidad de quien la envía.

30. Dos solicitudes incompatibles sobre el mismo equipo no pueden generar dos préstamos vigentes.

Condiciones de calidad aplicables

31. RNF-002: comprobar la sesión para registrar el préstamo y aplicar los permisos del flujo. 32. RNF-003: guardar préstamo y ocupación del equipo como un único resultado; conservarlos tras  reiniciar el servicio.

33. RNF-004 y RNF-005: completar la selección y confirmación con teclado, campos identificables y  controles utilizables en computador y móvil.

34. RNF-006: admitir hasta diez solicitudes de creación de préstamos por minuto y rechazar la adicional. 35. RNF-007: mostrar la fecha en español y hora local, conservando el instante registrado.

Resultado esperado

Un préstamo aceptado identifica al beneficiario y al equipo, queda activo con fecha registrada y deja el  dispositivo ocupado. Un rechazo no crea una asignación adicional.
