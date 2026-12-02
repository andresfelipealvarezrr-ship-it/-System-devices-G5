# Ficha original HU-028

Fuente: documento Historias de Usuario Device Systems suministrado en clase. Transcripción de apoyo; contrastar con el documento original.

HU-028 Comunicar errores de operación

Actor principal: Visitante o persona usuaria.

Prioridad: Alta.

Requisito relacionado: RF-028.

Reglas de negocio: Sin regla específica.

Dependencias: RF-006, RNF-001, RNF-006 y RNF-008.

Historia de usuario

Como visitante o persona usuaria, quiero recibir mensajes comprensibles cuando una consulta u operación no  se puede completar, para entender el motivo del rechazo y disponer del identificador de atención cuando esté  disponible.

Descripción

La aplicación diferencia los errores de datos de los fallos generales. Los errores de campo aparecen junto al  dato afectado; los generales se notifican de forma comprensible e incluyen el identificador de atención cuando  exista. La falta de permiso se distingue de una sesión inválida y no se exponen detalles internos.

Precondiciones

26. Una operación o consulta produce un error de datos, acceso, registro inexistente, conflicto, límite de  uso o conexión.

Flujo principal

1. Realizar una consulta o una operación.

2. Recibir su resultado de error.

3. Identificar el campo afectado o la categoría del fallo general.

4. Presentar el aviso en el campo o una notificación general comprensible.

5. Incluir el identificador de atención cuando esté disponible, sin inventarlo ni exponer información interna. Criterios de aceptación

CA-HU-028-01 Datos inválidos

6. Dado que uno de los datos ingresados es rechazado,

7. Cuando se recibe el error de validación,

8. Entonces el mensaje identifica el problema junto al campo correspondiente.

CA-HU-028-02 Fallo general con identificador

9. Dado que una operación falla y la respuesta incluye un identificador de atención,

10. Cuando se presenta la notificación,

11. Entonces el mensaje es comprensible e incluye el identificador recibido sin exponer detalles internos.

CA-HU-028-03 Fallo sin identificador

12. Dado que ocurre un fallo y no hay identificador disponible,

13. Cuando se presenta el aviso,

14. Entonces se informa el error sin inventar un identificador.

CA-HU-028-04 Permiso y sesión diferenciados

15. Dado que la operación se rechaza por falta de permiso o por sesión inválida,

16. Cuando se comunica el rechazo,

17. Entonces el mensaje distingue ambos motivos; una falta de permiso no se trata como si la sesión fuera  inválida.

CA-HU-028-05 Registro inexistente y conflicto

18. Dado que la operación se rechaza por un registro inexistente o por un conflicto, 19. Cuando se presenta el aviso,

20. Entonces se comunica el motivo que corresponde, sin anunciar que la operación fue exitosa.

CA-HU-028-06 Exceso de solicitudes

21. Dado que se supera el límite de uso de una operación,

22. Cuando se recibe el rechazo,

23. Entonces se informa el exceso de intentos sin confundirlo con datos inválidos o falta de permiso.

CA-HU-028-07 Fallo de conexión o servicio

24. Dado que la consulta no puede completarse por conexión o indisponibilidad del servicio, 25. Cuando se muestra su resultado,

26. Entonces se informa el fallo real sin simular éxito, datos ni una lista vacía.

Reglas y restricciones

27. No se muestran contraseñas ni detalles internos del servicio.

28. El identificador de atención solo se incluye si está disponible.

29. Los rechazos y fallos no se convierten en confirmaciones de éxito.

Condiciones de calidad aplicables

30. RNF-001: mantener las contraseñas fuera de los mensajes y respuestas visibles. 31. RNF-004: identificar errores de campo y anunciar las notificaciones para que puedan percibirse. 32. RNF-005: mantener los mensajes legibles en computador y móvil.

33. RNF-006: distinguir los rechazos por los límites de uso definidos.

34. RNF-008: conservar el identificador de respuesta disponible para relacionar el aviso con la atención  registrada.
