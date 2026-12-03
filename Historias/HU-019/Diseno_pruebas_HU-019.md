# Diseño de pruebas · HU-019 Consultar el panel de préstamos

Estado: **borrador de diseño. No ejecutado. Revisión del grupo 4 pendiente.**
Fuente: [Ficha original](Ficha_original.md) · [Matriz inicial](Matriz_inicial.md).
Los resultados esperados son expectativas derivadas de la ficha, no resultados observados.

## 1. Alcance y supuestos

- Se prueba el panel de préstamos (soporte y administración), sus filtros, contadores, acceso y comportamiento ante errores.
- Se verifican también las condiciones de calidad aplicables: RNF-002, RNF-003, RNF-004, RNF-005 y RNF-007.
- Supuesto S1: los filtros combinados se aplican con "y" (todas las condiciones a la vez). La ficha no lo dice; ver pregunta Q2.
- Supuesto S2: los contadores por estado reflejan **todos** los préstamos, no solo los filtrados. La ficha no lo dice; ver pregunta Q1.
- Supuesto S3: el correo parcial no distingue mayúsculas de minúsculas. Ver pregunta Q3.
- Los pasos están escritos para ejecución manual. Si el equipo define una herramienta de automatización (por ejemplo, pruebas de API o de interfaz), cada caso se convierte en script sin cambiar su dato ni su resultado esperado.

## 2. Datos ficticios

**Personas**

| Id | Nombre | Correo | Rol |
|---|---|---|---|
| U-01 | Ana Pérez | ana.perez@devsys.test | usuario |
| U-02 | Luis Gómez | luis.gomez@devsys.test | usuario |
| U-03 | Sofía Torres | sofia.torres@devsys.test | usuario |
| S-01 | Marta Ríos | marta.rios@devsys.test | soporte |
| A-01 | Carlos Vega | carlos.vega@devsys.test | administrador |

**Dispositivos y préstamos**

| Préstamo | Beneficiario | Dispositivo | Tipo | Estado | Fecha de devolución |
|---|---|---|---|---|---|
| P-01 | Ana Pérez | DS-LAP-001 | portátil | activo | — |
| P-02 | Luis Gómez | DS-TAB-001 | tableta | activo | — |
| P-03 | Ana Pérez | DS-LAP-002 | portátil | vencido | — |
| P-04 | Luis Gómez | DS-PRO-001 | proyector | devuelto | 2026-11-20 19:30 UTC (2:30 p. m. hora Colombia) |
| P-05 | Sofía Torres | DS-TAB-002 | tableta | devuelto | 2026-11-21 15:00 UTC (10:00 a. m. hora Colombia) |

Contadores esperados con estos datos: **activos 2 · vencidos 1 · devueltos 2** (total 5).

## 3. Matriz completada

| Criterio | Escenario | Caso | Dato | Script | Estado |
|---|---|---|---|---|---|
| CA-HU-019-01 Consulta autorizada | Soporte y administrador abren el panel con préstamos de los tres estados | CP-019-01 | Sección 2 completa; S-01 y A-01 | Sección 4, CP-019-01 | Diseñado, sin ejecutar |
| CA-HU-019-02 Aplicación de filtros | Cada filtro por separado, combinado, y sin modificar registros | CP-019-02 a CP-019-04 | Sección 2; valores de filtro en cada caso | Sección 4 | Diseñado, sin ejecutar |
| CA-HU-019-03 Conservación de la consulta | Recargar, abrir el enlace, volver con Atrás, sesión vencida | CP-019-05 | Filtro estado=activo y tipo=portátil | Sección 4, CP-019-05 | Diseñado, sin ejecutar |
| CA-HU-019-04 Acceso no permitido | Sin sesión, rol usuario, llamada directa al servicio, enlace compartido | CP-019-06 | U-01, sin sesión | Sección 4, CP-019-06 | Diseñado, sin ejecutar |
| CA-HU-019-05 Consulta vacía | Filtros válidos sin coincidencias | CP-019-07 | estado=vencido y tipo=proyector | Sección 4, CP-019-07 | Diseñado, sin ejecutar |
| CA-HU-019-06 Filtro inválido o fallo de consulta | Valor fuera de catálogo, parámetros manipulados, servicio caído | CP-019-08 | estado=perdido; servicio detenido | Sección 4, CP-019-08 | Diseñado, sin ejecutar |
| RNF-003 / reglas 24 y 25 | Coherencia con devoluciones y vencimientos | CP-019-09 | P-01 y P-02 | Sección 4, CP-019-09 | Diseñado, sin ejecutar |
| RNF-004 | Operación con teclado | CP-019-10 | S-01 | Sección 4, CP-019-10 | Diseñado, sin ejecutar |
| RNF-005 | Lectura en móvil | CP-019-11 | S-01, ancho 360 px | Sección 4, CP-019-11 | Diseñado, sin ejecutar |
| RNF-007 | Fechas en español y hora local | CP-019-12 | P-04 y P-05 | Sección 4, CP-019-12 | Diseñado, sin ejecutar |

Cobertura diseñada: 6 de 6 criterios de aceptación y 5 condiciones de calidad. Cobertura ejecutada: 0.

## 4. Casos y scripts

Precondición general: base de datos cargada con la sección 2 y servicio en marcha.

### CP-019-01 · Consulta autorizada (CA-01)
1. Iniciar sesión como S-01 (soporte). Abrir el panel de préstamos.
2. Verificar que aparecen 5 filas y que cada una muestra beneficiario y dispositivo identificables.
3. Verificar contadores: activos 2, vencidos 1, devueltos 2.
4. Cerrar sesión, iniciar como A-01 (administrador) y repetir 2 y 3.

Esperado: mismas 5 filas y mismos contadores para ambos roles; se ven los tres estados.

### CP-019-02 · Filtros individuales (CA-02)
Partir siempre del panel sin filtros.

| Paso | Filtro | Esperado |
|---|---|---|
| a | estado = activo | P-01, P-02 |
| b | estado = vencido | P-03 |
| c | estado = devuelto | P-04, P-05 |
| d | usuario = Ana Pérez | P-01, P-03 |
| e | dispositivo = DS-TAB-001 | P-02 |
| f | correo parcial = "perez" | P-01, P-03 |
| g | correo parcial = "GOMEZ" | P-02, P-04 (según S3) |
| h | tipo = tableta | P-02, P-05 |

Esperado: cada listado contiene únicamente los préstamos indicados; ninguno de los que no cumplen.

### CP-019-03 · Filtros combinados (CA-02)
1. estado = activo y tipo = portátil. Esperado: solo P-01.
2. estado = devuelto y usuario = Luis Gómez. Esperado: solo P-04.
3. correo parcial = "devsys" y estado = vencido. Esperado: solo P-03.

### CP-019-04 · La consulta no modifica registros (CA-02, regla 25)
1. Exportar o anotar el estado de los 5 préstamos y de la disponibilidad de los 5 dispositivos.
2. Aplicar y quitar al menos cinco filtros distintos y recargar.
3. Comparar con el estado inicial.

Esperado: estados, fechas y disponibilidad idénticos; ningún registro nuevo.

### CP-019-05 · Conservación de la consulta (CA-03)
1. Como S-01, aplicar estado = activo y tipo = portátil. Copiar la dirección.
2. Recargar la página. Esperado: controles y resultado conservan los filtros (solo P-01).
3. Abrir la dirección copiada en una pestaña nueva con la misma sesión. Esperado: igual.
4. Cambiar el filtro a estado = vencido y pulsar Atrás. Esperado: vuelven los filtros anteriores y su resultado.
5. Cerrar sesión y abrir la dirección copiada. Esperado: se solicita ingreso y no se muestran datos.

### CP-019-06 · Acceso no permitido (CA-04, regla 26, RNF-002)
1. Sin sesión, abrir la dirección del panel. Esperado: se solicita ingreso; no se muestran préstamos ni contadores.
2. Iniciar como U-01 (rol usuario) y abrir la dirección del panel. Esperado: se informa acceso no permitido; no se muestran datos.
3. Con el token de U-01, y luego sin token, consultar directamente el servicio que alimenta el panel. Esperado: rechazo; la respuesta no contiene préstamos.
4. Como S-01, copiar una dirección con filtros y abrirla con la sesión de U-01. Esperado: acceso no permitido; el enlace no concede permisos.

Verificar que los resultados de 1 y 2 son distintos entre sí, como pide el criterio ("según corresponda").

### CP-019-07 · Consulta vacía (CA-05)
1. Como S-01, aplicar estado = vencido y tipo = proyector.
2. Esperado: mensaje de ausencia de resultados; no aparece como error ni con estilo de fallo; los controles siguen disponibles para cambiar el filtro.

### CP-019-08 · Filtro inválido o fallo de consulta (CA-06)
1. Modificar la dirección a estado=perdido. Esperado: error que indica filtro inválido; no se muestra lista vacía ni préstamos.
2. Dirección con tipo=inexistente. Esperado: igual que el paso anterior.
3. Dirección con un parámetro repetido o vacío (estado= o estado=activo&estado=vencido). Esperado: error o comportamiento definido; nunca resultados inventados. Registrar el comportamiento real y contrastarlo con el cliente (Q4).
4. Detener el servicio o simular respuesta 500 y abrir el panel. Esperado: mensaje de error de servicio; no se muestra una lista vacía ni datos antiguos como si fueran actuales.
5. Verificar que el mensaje no expone detalles internos (trazas, rutas, nombres de tablas).

### CP-019-09 · Coherencia con otras historias (RNF-003)
1. Registrar la devolución de P-01 con HU-020. Abrir el panel. Esperado: P-01 devuelto; contadores activos 1, devueltos 3.
2. Marcar P-02 como vencido con HU-021. Esperado: P-02 vencido; contadores activos 0, vencidos 2, devueltos 3.
3. Reiniciar el servicio y consultar de nuevo. Esperado: mismos datos.
4. Verificar que la suma de contadores es igual al total de filas sin filtro.

### CP-019-10 · Teclado (RNF-004)
1. Sin usar el ratón, recorrer con Tab todos los filtros y el botón de aplicar.
2. Seleccionar valores, aplicar con Enter y llegar al listado.
Esperado: orden de foco lógico, foco visible, cada campo con etiqueta identificable, aplicar y limpiar accesibles sin ratón.

### CP-019-11 · Móvil (RNF-005)
1. Abrir el panel con ancho de 360 px.
2. Aplicar un filtro y leer listado y contadores.
Esperado: sin desplazamiento horizontal de la página, contadores legibles, filas comprensibles, controles pulsables.

### CP-019-12 · Fechas (RNF-007)
1. Revisar P-04 y P-05 en el panel.
2. Esperado: fechas en español, hora local de Colombia (P-04: 20 de noviembre de 2026, 2:30 p. m.; P-05: 21 de noviembre de 2026, 10:00 a. m.).
3. Comparar el instante guardado en la base de datos con los valores en UTC de la sección 2. Esperado: sin alteración.

## 5. Observaciones sobre la ficha

- La ficha es una transcripción de apoyo: hay que contrastarla con el documento original de clase, sobre todo las dependencias RF-027 y RF-029, que no se explican.
- La numeración de la transcripción continúa entre secciones (precondiciones 36 y 37, criterios desde 6, etc.). Es un artefacto de copia; no cambia el contenido.
- CA-03 condiciona la recuperación de filtros a que se conserve el permiso, pero no dice qué se muestra si la sesión caduca. El caso CP-019-05 paso 5 propone el comportamiento esperado (se pide ingreso, sin datos); confirmarlo con el grupo revisor.
- Falta definir "filtro inválido" (CA-06). Se asumió: valor fuera del catálogo de estados o tipos y parámetros mal formados.
- No hay criterio de paginación ni límite de filas. Si el panel crece, un listado sin paginar puede fallar o ser lento.
- No hay criterio sobre entradas hostiles en "correo parcial" (por ejemplo, caracteres especiales). Propuesta de caso adicional si el cliente lo incluye: correo parcial = `' OR 1=1 --` y `<script>`; esperado: tratado como texto, sin resultados y sin error interno.

## 6. Preguntas para el cliente

- Q1. Los contadores por estado ¿cuentan todos los préstamos o solo los que cumplen los filtros?
- Q2. Al combinar filtros, ¿se exige que se cumplan todos a la vez?
- Q3. El correo parcial ¿distingue mayúsculas, tildes y espacios?
- Q4. ¿Qué debe ocurrir con un parámetro repetido o vacío en la dirección?
- Q5. ¿Se espera paginación u orden por defecto en el listado?
- Q6. ¿El filtro "usuario" busca por nombre, por identificador o por ambos?

## 7. Trazabilidad

| Criterio o condición | Casos |
|---|---|
| CA-HU-019-01 | CP-019-01 |
| CA-HU-019-02 | CP-019-02, CP-019-03, CP-019-04 |
| CA-HU-019-03 | CP-019-05 |
| CA-HU-019-04 | CP-019-06 |
| CA-HU-019-05 | CP-019-07 |
| CA-HU-019-06 | CP-019-08 |
| RNF-002 | CP-019-05, CP-019-06 |
| RNF-003 | CP-019-04, CP-019-09 |
| RNF-004 | CP-019-10 |
| RNF-005 | CP-019-11 |
| RNF-007 | CP-019-12 |

Ejecución y evaluación: **no ejecutadas**. No marcar Hecho hasta cumplir el DoD del plan (revisión independiente resuelta y evidencia real).
