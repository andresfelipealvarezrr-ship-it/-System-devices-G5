# SCR-PRE-DEV-008

Estado: diseño preliminar; no ejecutado.

## PRE-DEV-008 / SCR-PRE-DEV-008 · Fecha y hora local
**Referencia:** RNF-007, CA-CC-013; HU-020. **Dato:** P-08 devuelto con instante de devolución T-08 conocido obtenido del servicio; zonas America/Bogota y Europe/Madrid. **Precondición:** acceso autorizado al instante registrado y posibilidad de consultar la visualización en ambas zonas.
1. Registrar T-08 y su zona original sin modificarlo.
2. Consultar P-08 con la primera zona configurada; anotar fecha y hora visibles.
3. Repetir en la segunda zona; anotar fecha y hora visibles.
4. Verificar que ambas presentaciones están en español, corresponden a la hora local de cada zona y representan el mismo instante T-08. Si no se puede determinar la zona o consultar el instante, registrar bloqueo.


Ver [datos y matriz](../../Matriz_y_datos.md) y [ambiente](../../Revision_y_ambiente.md).


**Dato D-008 propuesto:** fecha original `2026-12-02T15:00:00Z`; consultar en `America/Bogota` (2 de diciembre de 2026, 10:00) y `Europe/Madrid` (2 de diciembre de 2026, 16:00). Comprobar la conversión y presentación en español. Se necesita confirmar el mecanismo de configuración de zonas y acceso al instante del servicio.
