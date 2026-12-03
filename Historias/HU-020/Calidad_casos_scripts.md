# Comprobaciones de calidad HU-020

Estado: diseño preliminar, no ejecutado. Previamente confirmar ambiente, dispositivos, zonas horarias y mecanismo para consultar el instante original. No se fijan tamaños, rutas ni formatos no establecidos por la ficha.

## PRE-DEV-007 / SCR-PRE-DEV-007 · Computador y móvil
**Referencia:** RNF-005, lectura y operación; HU-020. **Dato:** dos préstamos ficticios independientes P-07A y P-07B activos, con E-07A y E-07B ocupados; cuenta autorizada S-07. **Precondición:** ambiente preparado y tipos de dispositivos disponibles.
1. En computador, iniciar sesión como soporte; localizar P-07A y comprobar que se leen datos y controles necesarios.
2. Seleccionar Devolver; comprobar que el resultado y la fecha se pueden leer y que se puede consultar el estado devuelto y dispositivo disponible.
3. En teléfono móvil repetir con P-07B; comprobar que controles y mensajes se pueden leer y usar, sin texto cortado ni acciones ocultas, y que la devolución se registra.
4. Registrar el tipo de dispositivo y resultado observado en una ejecución real. Si algún control no se puede utilizar o leer, documentar el fallo; si falta ambiente, registrar bloqueo.

## PRE-DEV-008 / SCR-PRE-DEV-008 · Fecha y hora local
**Referencia:** RNF-007, CA-CC-013; HU-020. **Dato:** P-08 devuelto con instante de devolución T-08 conocido obtenido del servicio; zonas America/Bogota y Europe/Madrid. **Precondición:** acceso autorizado al instante registrado y posibilidad de consultar la visualización en ambas zonas.
1. Registrar T-08 y su zona original sin modificarlo.
2. Consultar P-08 con la primera zona configurada; anotar fecha y hora visibles.
3. Repetir en la segunda zona; anotar fecha y hora visibles.
4. Verificar que ambas presentaciones están en español, corresponden a la hora local de cada zona y representan el mismo instante T-08. Si no se puede determinar la zona o consultar el instante, registrar bloqueo.


**Dato D-008 propuesto:** fecha original `2026-12-02T15:00:00Z`; consultar en `America/Bogota` (2 de diciembre de 2026, 10:00) y `Europe/Madrid` (2 de diciembre de 2026, 16:00). Comprobar la conversión y presentación en español. Se necesita confirmar el mecanismo de configuración de zonas y acceso al instante del servicio.
