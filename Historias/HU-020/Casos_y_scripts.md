# Casos y scripts manuales · HU-020

Estado de todos los casos: **no ejecutado**. Los identificadores de datos están en [Matriz y datos](Matriz_y_datos.md). Para todos se requiere un ambiente autorizado y una forma confirmada de preparar y consultar los datos. Sin ella el recorrido queda bloqueado, no aprobado.

## PRE-DEV-001 / SCR-PRE-DEV-001 — Devolución activa
**Criterio:** CA-HU-020-01. **Dato:** D-001. **Precondición:** S-01 tiene sesión vigente; P-01 activo y E-01 ocupado.
1. Abrir el panel con S-01 y localizar P-01; verificar que está activo y asociado a E-01/U-01.
2. Seleccionar Devolver para P-01; comprobar que se informa el resultado de la acción.
3. Consultar el préstamo y su historial; verificar estado devuelto, fecha registrada y conservación de usuario, equipo y asignación.
4. Consultar el inventario antes de otra asignación; verificar que E-01 está disponible.

## PRE-DEV-002 / SCR-PRE-DEV-002 — Devolución vencida
**Criterio:** CA-HU-020-02. **Dato:** D-002. **Precondición:** A-01 con sesión; P-02 vencido y E-02 ocupado.
1. Abrir el panel y localizar P-02; verificar estado vencido y su dispositivo.
2. Seleccionar Devolver; consultar P-02 y comprobar estado devuelto y fecha de devolución registrada.
3. Consultar inventario antes de una nueva asignación; comprobar que E-02 está disponible.

## PRE-DEV-003 / SCR-PRE-DEV-003 — Devolución repetida
**Criterio:** CA-HU-020-03. **Dato:** D-003. **Precondición:** P-03 devuelto; registrar fecha F-03 y datos de historial antes del intento.
1. Consultar P-03 y anotar fecha y datos existentes.
2. Intentar devolver P-03 nuevamente mediante el mecanismo disponible y autorizado; verificar aviso de que ya fue devuelto. Si la interfaz impide el intento y no hay otra vía documentada, registrar bloqueo y pedir aclaración.
3. Consultar de nuevo P-03; comprobar que F-03 y datos anteriores permanecen iguales.

## PRE-DEV-004 / SCR-PRE-DEV-004 — Préstamo inexistente
**Criterio:** CA-HU-020-04. **Dato:** D-004. **Precondición:** P-404 inexistente; guardar estado de P-04 y E-04.
1. Consultar P-04/E-04 y registrar sus estados iniciales.
2. Intentar registrar la devolución de P-404 por el mecanismo de prueba autorizado; verificar rechazo. Si falta ese mecanismo, registrar bloqueo.
3. Consultar P-04 y E-04; verificar que préstamo y disponibilidad no cambiaron.

## PRE-DEV-005 / SCR-PRE-DEV-005 — Permisos insuficientes
**Criterio:** CA-HU-020-05. **Dato:** D-005. **Precondición:** P-05 activo, E-05 ocupado; disponer de sesión U-05 y de una variante sin sesión.
1. Registrar estado inicial de P-05/E-05 con un perfil autorizado y cerrar esa sesión.
2. Con U-05 intentar la devolución por la vía de prueba autorizada; comprobar que la operación se impide. Repetir con la variante sin sesión.
3. Con perfil autorizado, consultar P-05/E-05; comprobar que ambos conservan su estado inicial. Si no puede intentarse la operación en el ambiente, registrar bloqueo y solicitar aclaración.

## PRE-DEV-006 / SCR-PRE-DEV-006 — Persistencia tras reinicio
**Criterio:** CA-HU-020-06; RNF-003. **Dato:** D-006. **Precondición:** S-01 con sesión, P-06 activo y E-06 ocupado; reinicio autorizado del servicio de prueba.
1. Devolver P-06 y comprobar que queda devuelto, registra fecha, conserva historial y libera E-06.
2. Guardar los valores observados y reiniciar el servicio de prueba mediante el procedimiento autorizado.
3. Consultar P-06, su historial y E-06 sin realizar una nueva asignación; verificar que se conservan estado devuelto, fecha e historial y que E-06 continúa disponible. Si no se autoriza el reinicio, registrar bloqueo.

## Calidad adicional
RNF-005 y RNF-007 se identifican en el plan, pero aún requieren escenarios, datos y scripts específicos: no se declara su cobertura completa.
