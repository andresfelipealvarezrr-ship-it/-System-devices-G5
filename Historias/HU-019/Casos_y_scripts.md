# HU-019 · Banco preliminar de casos y scripts

Todos los datos son ficticios; los identificadores son etiquetas. El ambiente, la creación de registros, las rutas y las herramientas para provocar fallos se deben confirmar. Si no están disponibles, se registra bloqueo; no se inventan resultados. Cada recorrido es independiente y requiere restaurar su estado inicial.

## PRE-019-01

**Criterio:** CA-HU-019-01 · **Escenario:** Consulta autorizada · **Dato:** D-019-01 · **Script:** SCR-019-01 · **Estado:** No ejecutado.

**Preparación:** Soporte S01; préstamos P01 activo, P02 vencido y P03 devuelto con beneficiarios y equipos distintos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Abrir el panel y observar registros y contadores.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se identifican usuario y dispositivo de cada registro y los contadores corresponden a los estados guardados.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-019-02

**Criterio:** CA-HU-019-02 · **Escenario:** Filtros · **Dato:** D-019-02 · **Script:** SCR-019-02 · **Estado:** No ejecutado.

**Preparación:** P01 activo de Ana, portátil; P02 vencido de Bruno, monitor; correos ficticios distintos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Aplicar filtro de estado activo y comparar resultados contra los datos; repetir por usuario, dispositivo, correo parcial y tipo.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Cada consulta devuelve solo coincidencias; no modifica registros.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-019-03

**Criterio:** CA-HU-019-03 · **Escenario:** Conservación de consulta · **Dato:** D-019-03 · **Script:** SCR-019-03 · **Estado:** No ejecutado.

**Preparación:** Soporte autorizado y filtro estado activo aplicado con coincidencias conocidas.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Recargar, abrir enlace guardado y volver con Atrás tras navegar; comparar filtros y resultados.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se recuperan filtros y resultados de la dirección mientras conserva permiso.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-019-04

**Criterio:** CA-HU-019-04 · **Escenario:** Acceso no permitido · **Dato:** D-019-04 · **Script:** SCR-019-04 · **Estado:** No ejecutado.

**Preparación:** U01 con rol usuario y navegador sin sesión en dos recorridos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Intentar abrir el panel con cada situación.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Sin sesión se solicita ingreso; con usuario se informa acceso no permitido; no se muestran datos ni ejecuta operación restringida.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-019-05

**Criterio:** CA-HU-019-05 · **Escenario:** Consulta sin coincidencias · **Dato:** D-019-05 · **Script:** SCR-019-05 · **Estado:** No ejecutado.

**Preparación:** Soporte autorizado; registro solo para Ana; filtro válido por usuario Bruno sin préstamos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Aplicar filtro por Bruno.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se informa ausencia de resultados, sin presentarla como fallo.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-019-06

**Criterio:** CA-HU-019-06 · **Escenario:** Filtro inválido y fallo de servicio · **Dato:** D-019-06 · **Script:** SCR-019-06 · **Estado:** No ejecutado.

**Preparación:** Soporte autorizado; medio aprobado para filtro inválido y fallo de consulta.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Provocar cada condición por separado y consultar el panel.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se informa el error correspondiente sin simular lista vacía ni inventar préstamos.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.
