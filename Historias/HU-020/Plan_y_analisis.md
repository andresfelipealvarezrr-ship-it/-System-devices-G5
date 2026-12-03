# Plan y análisis · HU-020

## Objetivo y alcance
Comprobar que soporte o administración puede devolver un préstamo activo o vencido y que se preserva su historial, sin alterar otros registros ante rechazos. Se cubren los seis criterios CA-HU-020-01 a 06.

Actores: soporte y administrador. Dependencias: inicio de sesión, préstamos, panel y persistencia (RF-002, RF-018, RF-019, RNF-002 y RNF-003). La devolución es distinta al marcado de vencido.

## Riesgos
- Alta: liberar un equipo sin registrar la devolución o borrar historial.
- Alta: permitir modificaciones sin permisos o registrar dos devoluciones.
- Alta: pérdida de datos tras reinicio o cambios en préstamos ajenos.

## Técnica
Caja negra funcional: particiones por estado del préstamo (activo, vencido, devuelto, inexistente) y permisos. Además, comprobaciones de autorización RNF-002 y persistencia RNF-003. RNF-005: comprobar lectura y operación en computador y móvil; RNF-007: contrastar fecha mostrada en español y hora local con el instante registrado. Estas comprobaciones adicionales requieren ambiente y valores concretos por definir.

## Entrada y salida
Entrada: ficha clara, datos ficticios preparados, acceso a sistema y permisos o mecanismo de prueba aprobados. Salida del diseño: seis criterios enlazados a casos y scripts, datos claros y revisión independiente resuelta. Salida de ejecución: resultados e incidencias reales registrados, si se autoriza y existe ambiente. Actualmente: no ejecutado.

## Preguntas abiertas
1. ¿Cómo preparar y consultar préstamos y equipos, y reiniciar el servicio de prueba? ¿Hay ambiente autorizado?
2. ¿Cómo intentar la operación de un préstamo inexistente o con permisos insuficientes cuando la interfaz no ofrece esa acción? Confirmar recurso y mecanismo sin inventar URLs.
3. ¿Qué perfiles, dispositivos, tamaños de pantalla y zonas horarias se usarán para RNF-005 y RNF-007?
