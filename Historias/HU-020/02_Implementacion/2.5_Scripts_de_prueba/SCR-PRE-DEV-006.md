# SCR-PRE-DEV-006

Estado: diseño preliminar; no ejecutado.

## PRE-DEV-006 / SCR-PRE-DEV-006 — Persistencia tras reinicio
**Criterio:** CA-HU-020-06; RNF-003. **Dato:** D-006. **Precondición:** S-01 con sesión, P-06 activo y E-06 ocupado; reinicio autorizado del servicio de prueba.
1. Devolver P-06 y comprobar que queda devuelto, registra fecha, conserva historial y libera E-06.
2. Guardar los valores observados y reiniciar el servicio de prueba mediante el procedimiento autorizado.
3. Consultar P-06, su historial y E-06 sin realizar una nueva asignación; verificar que se conservan estado devuelto, fecha e historial y que E-06 continúa disponible. Si no se autoriza el reinicio, registrar bloqueo.


Ver [datos y matriz](../../Matriz_y_datos.md) y [ambiente](../../Revision_y_ambiente.md).
