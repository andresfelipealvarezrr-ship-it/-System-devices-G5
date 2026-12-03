# SCR-PRE-ERR-014 · Relacionar identificador de atención

[Caso](../2.4_Casos_de_prueba/PRE-ERR-014.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-ERR-014. Respuesta controlada con identificador AT-001; acceso de lectura autorizado al registro de ensayo.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Provocar el fallo y registrar identificador de respuesta. | La respuesta contiene AT-001. |
| 2 | Comparar aviso y registro de la operación. | AT-001 permite relacionar respuesta, aviso y atención registrada sin exponer secretos. |

**Estado final previsto:** AT-001 permite relacionar respuesta, aviso y atención registrada sin exponer secretos.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
