# HU-018 · Banco preliminar de casos y scripts

Todos los datos son ficticios; los identificadores son etiquetas. El ambiente, la creación de registros, las rutas y las herramientas para provocar fallos se deben confirmar. Si no están disponibles, se registra bloqueo; no se inventan resultados. Cada recorrido es independiente y requiere restaurar su estado inicial.

## PRE-018-01

**Criterio:** CA-HU-018-01 · **Escenario:** Solicitud propia · **Dato:** D-018-01 · **Script:** SCR-018-01 · **Estado:** No ejecutado.

**Preparación:** Usuario U01 con sesión; equipo E01 disponible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Como U01 elegirse como beneficiario, seleccionar E01 y confirmar.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Préstamo activo a nombre de U01 con fecha; E01 ocupado.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-02

**Criterio:** CA-HU-018-02 · **Escenario:** Asignación por soporte · **Dato:** D-018-02 · **Script:** SCR-018-02 · **Estado:** No ejecutado.

**Preparación:** Soporte S01 autenticado; U02 activo; E02 disponible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Elegir U02 primero, después E02 y confirmar.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Préstamo asociado a U02, aunque S01 haya iniciado sesión.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-03

**Criterio:** CA-HU-018-03 · **Escenario:** Equipo en conflicto · **Dato:** D-018-03 · **Script:** SCR-018-03 · **Estado:** No ejecutado.

**Preparación:** U01 autenticado; E03 disponible al seleccionar; otra operación lo ocupa antes de confirmar.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Seleccionar E03; ocuparlo con otra operación autorizada; confirmar.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se rechaza, no hay segundo préstamo y se actualiza la lista de disponibles.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-04

**Criterio:** CA-HU-018-04 · **Escenario:** Beneficiario no permitido · **Dato:** D-018-04 · **Script:** SCR-018-04 · **Estado:** No ejecutado.

**Preparación:** Soporte S01; U04 inactivo; E04 disponible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Intentar confirmar préstamo para U04 usando mecanismo autorizado.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Rechazo sin asignación ni cambio de disponibilidad de E04.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-05

**Criterio:** CA-HU-018-05 · **Escenario:** Sesión inválida · **Dato:** D-018-05 · **Script:** SCR-018-05 · **Estado:** No ejecutado.

**Preparación:** U01 sin sesión vigente; E05 disponible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Intentar registrar préstamo por mecanismo autorizado.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Rechazo sin crear préstamo.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-06

**Criterio:** CA-HU-018-06 · **Escenario:** Filtro local · **Dato:** D-018-06 · **Script:** SCR-018-06 · **Estado:** No ejecutado.

**Preparación:** Lista ya cargada con E06 tipo portátil y E07 tipo monitor; observación de red disponible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Cambiar filtro local entre portátil y monitor y observar solicitudes.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se filtra el conjunto cargado; no hay consulta nueva por cada cambio.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-018-07

**Criterio:** CA-HU-018-07 · **Escenario:** Límite de creación · **Dato:** D-018-07 · **Script:** SCR-018-07 · **Estado:** No ejecutado.

**Preparación:** Usuario autorizado; 11 equipos disponibles y datos válidos; contador aislado; reloj visible.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Enviar diez solicitudes válidas dentro del minuto; intentar una undécima dentro de ese minuto.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** La undécima se rechaza por frecuencia y no crea préstamo; las primeras no se rechazan por límite.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.
