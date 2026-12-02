# Ficha original HU-019

Fuente: documento Historias de Usuario Device Systems suministrado en clase. Transcripción de apoyo; contrastar con el documento original.

HU-019 Consultar el panel de préstamos

Actor principal: Personal de soporte o administrador.

Prioridad: Alta.

Requisito relacionado: RF-019.

Reglas de negocio: Sin regla específica.

Dependencias: RF-002, RF-018, RF-027, RF-029 y RNF-002.

Historia de usuario

Como personal de soporte o administrador, quiero consultar y filtrar el panel de préstamos con la  identificación de personas y equipos, para supervisar las asignaciones activas, vencidas y devueltas.

Descripción

El panel presenta préstamos con los datos que permiten identificar a su usuario y dispositivo, y contadores por  estado. La consulta admite filtros por estado, usuario, dispositivo, correo parcial y tipo de dispositivo. Los  filtros se mantienen en la dirección para recuperar la consulta.

Precondiciones

36. Sesión vigente de soporte o administrador.

37. Acceso al panel de préstamos.

Flujo principal

1. Abrir el panel de préstamos.

2. Consultar los registros y los contadores por estado.

3. Elegir los filtros por estado, usuario, dispositivo, correo parcial o tipo de dispositivo. 4. Aplicar la consulta.

5. Presentar las coincidencias conservando los filtros y sin modificar los préstamos.

Criterios de aceptación

CA-HU-019-01 Consulta autorizada

6. Dado que tengo una sesión de soporte o administrador y existen préstamos de distintos estados, 7. Cuando abro el panel,

8. Entonces se muestran los préstamos con su usuario y dispositivo identificables y los contadores por  estado.

CA-HU-019-02 Aplicación de filtros

9. Dado que existen registros que cumplen y otros que no cumplen las condiciones elegidas, 10. Cuando aplico filtros de estado, usuario, dispositivo, correo parcial o tipo de dispositivo, 11. Entonces el listado presenta únicamente los préstamos que coinciden con las condiciones aplicadas.

CA-HU-019-03 Conservación de la consulta

12. Dado que he aplicado filtros en el panel,

13. Cuando recargo, abro su enlace o regreso con Atrás,

14. Entonces los controles y resultados recuperan los filtros de la dirección, siempre que conserve el  permiso de acceso.

CA-HU-019-04 Acceso no permitido

15. Dado que no he iniciado sesión o tengo rol usuario,

16. Cuando intento abrir el panel administrativo,

17. Entonces no se muestran sus datos ni se ejecuta una operación restringida; se solicita ingreso o se  informa acceso no permitido, según corresponda.

CA-HU-019-05 Consulta vacía

18. Dado que los filtros son válidos pero no tienen coincidencias,

19. Cuando aplico la consulta,

20. Entonces se informa la ausencia de resultados sin presentarla como un fallo.

CA-HU-019-06 Filtro inválido o fallo de consulta

21. Dado que la consulta contiene un filtro inválido o el servicio falla,

22. Cuando intento consultar el panel,

23. Entonces se informa el error correspondiente, sin sustituirlo por una lista vacía o préstamos  inventados.

Reglas y restricciones

24. Incluye préstamos activos, vencidos y devueltos.

25. La consulta y sus filtros no modifican los registros.

26. Compartir el enlace del panel no concede permisos a otro perfil.

Condiciones de calidad aplicables

27. RNF-002: comprobar sesión y rol de soporte o administrador al consultar el panel. 28. RNF-003: presentar información coherente con los préstamos y la disponibilidad guardados. 29. RNF-004 y RNF-005: permitir operar filtros mediante teclado y leer listados y contadores en  computador y móvil.

30. RNF-007: presentar las fechas en español y hora local cuando se muestren.

Resultado esperado

El personal autorizado dispone de una consulta filtrada y coherente de los préstamos, con beneficiarios,  equipos y contadores por estado.
