# HU-021 · Banco preliminar de casos y scripts

Todos los datos son ficticios; los identificadores son etiquetas. El ambiente, la creación de registros, las rutas y las herramientas para provocar fallos se deben confirmar. Si no están disponibles, se registra bloqueo; no se inventan resultados. Cada recorrido es independiente y requiere restaurar su estado inicial.

## PRE-021-01

**Criterio:** CA-HU-021-01 · **Escenario:** Marcado manual · **Dato:** D-021-01 · **Script:** SCR-021-01 · **Estado:** No ejecutado.

**Preparación:** Soporte S01; P01 activo y E01 ocupado.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Seleccionar Marcar vencido en el panel y consultar P01.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** P01 aparece vencido y no devuelto.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-021-02

**Criterio:** CA-HU-021-02 · **Escenario:** Equipo ocupado · **Dato:** D-021-02 · **Script:** SCR-021-02 · **Estado:** No ejecutado.

**Preparación:** P02 marcado vencido y E02 asociado ocupado.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Consultar P02 y E02 en inventario.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** E02 sigue no disponible y conserva la asignación.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-021-03

**Criterio:** CA-HU-021-03 · **Escenario:** Acción web restringida · **Dato:** D-021-03 · **Script:** SCR-021-03 · **Estado:** No ejecutado.

**Preparación:** Préstamo activo; usuario U01 sin perfil administrativo y navegador sin sesión.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Intentar utilizar la acción web con usuario y luego sin sesión.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Ninguno accede a la función administrativa del panel.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-021-04

**Criterio:** CA-HU-021-04 · **Escenario:** Sin vencimiento automático · **Dato:** D-021-04 · **Script:** SCR-021-04 · **Estado:** No ejecutado.

**Preparación:** P04 activo; no se ha realizado el marcado manual.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Consultar el estado sin ejecutar marcado.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** El sistema no calcula ni aplica automáticamente una fecha de vencimiento.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-021-05

**Criterio:** CA-HU-021-05 · **Escenario:** Separación de devolución · **Dato:** D-021-05 · **Script:** SCR-021-05 · **Estado:** No ejecutado.

**Preparación:** P05 activo y E05 ocupado; mecanismo de cambio genérico autorizado para la prueba.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Intentar registrar devolución mediante cambio genérico; consultar préstamo y dispositivo.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** No se registra devolución por ese mecanismo; la devolución requiere la acción específica de HU-020.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-021-06

**Criterio:** CA-HU-021-06 · **Escenario:** Servicio público · **Dato:** D-021-06 · **Script:** SCR-021-06 · **Estado:** No ejecutado.

**Preparación:** P06 activo y E06 ocupado; acceso al servicio público de cambio genérico; sin sesión.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Solicitar marcado vencido por el servicio; consultar préstamo, dispositivo y acceso al panel.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** La operación pública no exige sesión; no devuelve ni libera el equipo, ni concede acceso al panel protegido.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.
