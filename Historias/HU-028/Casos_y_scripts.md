# HU-028 · Banco preliminar de casos y scripts

Todos los datos son ficticios; los identificadores son etiquetas. El ambiente, la creación de registros, las rutas y las herramientas para provocar fallos se deben confirmar. Si no están disponibles, se registra bloqueo; no se inventan resultados. Cada recorrido es independiente y requiere restaurar su estado inicial.

## PRE-028-01

**Criterio:** CA-HU-028-01 · **Escenario:** Dato inválido · **Dato:** D-028-01 · **Script:** SCR-028-01 · **Estado:** No ejecutado.

**Preparación:** Formulario con correo ficticio inválido `anaexample.test`; demás campos válidos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Enviar y observar el campo correo.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** El mensaje junto al campo identifica el problema.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-02

**Criterio:** CA-HU-028-02 · **Escenario:** Fallo con identificador · **Dato:** D-028-02 · **Script:** SCR-028-02 · **Estado:** No ejecutado.

**Preparación:** Respuesta controlada de fallo con identificador ficticio AT-001 y sin datos secretos.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Provocar fallo en entorno autorizado; observar aviso.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Aviso comprensible incluye AT-001 y no expone detalles internos.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-03

**Criterio:** CA-HU-028-03 · **Escenario:** Fallo sin identificador · **Dato:** D-028-03 · **Script:** SCR-028-03 · **Estado:** No ejecutado.

**Preparación:** Respuesta controlada de fallo sin identificador.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Provocar fallo y observar aviso.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se informa el error sin inventar identificador.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-04

**Criterio:** CA-HU-028-04 · **Escenario:** Permiso y sesión · **Dato:** D-028-04 · **Script:** SCR-028-04 · **Estado:** No ejecutado.

**Preparación:** Un rechazo por falta de permiso y otro por sesión inválida, preparados separadamente.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Provocar ambos rechazos y comparar mensajes.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Cada mensaje distingue su motivo; falta de permiso no se trata como sesión inválida.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-05

**Criterio:** CA-HU-028-05 · **Escenario:** Inexistente y conflicto · **Dato:** D-028-05 · **Script:** SCR-028-05 · **Estado:** No ejecutado.

**Preparación:** Una consulta de registro inexistente y una operación en conflicto, preparadas por separado.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Provocar cada error y observar aviso.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Cada aviso comunica el motivo correcto sin anunciar éxito.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-06

**Criterio:** CA-HU-028-06 · **Escenario:** Exceso de solicitudes · **Dato:** D-028-06 · **Script:** SCR-028-06 · **Estado:** No ejecutado.

**Preparación:** Operación con límite conocido y contador de prueba aislado.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Alcanzar el límite y enviar intento adicional dentro de la ventana.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Aviso informa exceso de intentos sin confundirlo con datos o permisos.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.

## PRE-028-07

**Criterio:** CA-HU-028-07 · **Escenario:** Conexión o servicio · **Dato:** D-028-07 · **Script:** SCR-028-07 · **Estado:** No ejecutado.

**Preparación:** Medio autorizado para simular conexión interrumpida y servicio indisponible por separado.

**Pasos propuestos:**

1. Preparar y verificar el estado inicial indicado mediante el ambiente autorizado.
2. Realizar consulta bajo cada condición y observar respuesta.
3. Consultar el resultado y, donde corresponda, los registros afectados.

**Resultado esperado:** Se informa fallo real sin simular éxito, datos ni lista vacía.

**Evidencia prevista:** capturas o registros pertinentes si se ejecuta. **Resultado observado:** pendiente.
