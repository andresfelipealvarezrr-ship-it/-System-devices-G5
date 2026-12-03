# Matriz de trazabilidad y datos · HU-020

[Fuente: ficha original](Ficha_original.md). Los seis criterios funcionales tienen caso y script diseñados; las dos condiciones de calidad tienen comprobaciones propuestas. Cobertura de diseño 6/6 criterios funcionales; el resultado depende de revisión independiente. Ejecución: 0/8. Una referencia en la matriz no demuestra ejecución ni aprobación.

| Criterio o condición | Escenario | Caso | Dato | Script | Ejecución |
|---|---|---|---|---|---|
| CA-HU-020-01 | ESC-PRE-DEV-001: Devolución activa | [PRE-DEV-001](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-001.md) | D-001 | [SCR-PRE-DEV-001](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-001.md) | No ejecutado |
| CA-HU-020-02 | ESC-PRE-DEV-002: Devolución vencida | [PRE-DEV-002](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-002.md) | D-002 | [SCR-PRE-DEV-002](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-002.md) | No ejecutado |
| CA-HU-020-03 | ESC-PRE-DEV-003: Devolución repetida | [PRE-DEV-003](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-003.md) | D-003 | [SCR-PRE-DEV-003](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-003.md) | No ejecutado |
| CA-HU-020-04 | ESC-PRE-DEV-004: Préstamo inexistente | [PRE-DEV-004](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-004.md) | D-004 | [SCR-PRE-DEV-004](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-004.md) | No ejecutado |
| CA-HU-020-05 / RNF-002 | ESC-PRE-DEV-005: Sin autorización | [PRE-DEV-005](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-005.md) | D-005 | [SCR-PRE-DEV-005](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-005.md) | No ejecutado |
| CA-HU-020-06 / RNF-003 | ESC-PRE-DEV-006: Persistencia tras reinicio | [PRE-DEV-006](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-006.md) | D-006 | [SCR-PRE-DEV-006](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-006.md) | No ejecutado |
| RNF-005 / CC-010 | ESC-PRE-DEV-007: Computador y móvil | [PRE-DEV-007](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-007.md) | D-007 | [SCR-PRE-DEV-007](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-007.md) | No ejecutado |
| RNF-007 / CC-013 | ESC-PRE-DEV-008: Fecha local | [PRE-DEV-008](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-008.md) | D-008 | [SCR-PRE-DEV-008](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-008.md) | No ejecutado |

## Datos ficticios y preparación

Se proponen etiquetas de prueba, no identificadores reales de producción. Solicitar a quien administra el ambiente de prueba la creación y consulta de los registros indicados. **No se conoce el procedimiento real, el formato de identificadores ni la URL**; si no se pueden preparar o consultar, marcar la prueba bloqueada al ejecutar. No se guardan contraseñas.

| Dato | Estado inicial reproducible solicitado |
|---|---|
| D-001 | Soporte S-01; persona Ana Prueba U-01; dispositivo Equipo Demo 01 E-01; préstamo P-01 activo asociado a U-01 y E-01; dispositivo ocupado; sin fecha de devolución. |
| D-002 | Administrador A-01; usuario Bruno Prueba U-02; Equipo Demo 02 E-02; P-02 vencido, asociado a U-02 y E-02; dispositivo ocupado y sin fecha de devolución. |
| D-003 | Soporte S-01; P-03 devuelto, usuario Carla Prueba U-03 y Equipo Demo 03 E-03; fecha registrada F-03 = 2026-12-02T15:00:00Z. Registrar disponibilidad actual sin asumirla. |
| D-004 | Soporte S-01; identificar P-404 confirmado inexistente. Como control, P-04 activo y E-04 ocupado; capturar ambos estados antes y después. |
| D-005 | U-05 con rol usuario, P-05 activo y E-05 ocupado. Preparar registro equivalente aislado para variante sin sesión; verificar ambos con cuenta autorizada. |
| D-006 | Soporte S-01; U-06; P-06 activo y E-06 ocupado. Tras devolver, impedir nuevas asignaciones hasta completar consulta y reinicio autorizado. |
| D-007 | Soporte S-07; dos préstamos activos independientes P-07A/P-07B con equipos E-07A/E-07B ocupados; un computador y un teléfono de prueba. |
| D-008 | Soporte S-08; P-08 devuelto con instante conocido 2026-12-02T15:00:00Z; zonas America/Bogota y Europe/Madrid. Resultado esperado: 10:00 en Bogotá y 16:00 en Madrid el 2 de diciembre de 2026, si el entorno usa esas reglas horarias; formato visible en español. |

[CSV de apoyo](02_Implementacion/2.3_Datos_de_prueba.csv). Las fechas y nombres son valores ficticios propuestos; requieren carga en el ambiente.
