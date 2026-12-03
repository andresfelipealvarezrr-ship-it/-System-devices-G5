# SCR-PRE-SOL-012 · Límite de once solicitudes

[Caso](../2.4_Casos_de_prueba/PRE-SOL-012.md) · [Datos](../2.3_Datos_de_prueba.md) · [Ambiente](../2.6_Ambiente_de_pruebas.md)

**Preparación:** D-SOL-012. Sesión válida; once equipos disponibles; once beneficiarios permitidos o solicitudes válidas; contador aislado.

| Paso | Acción o verificación | Resultado esperado |
|---:|---|---|
| 1 | Dentro del mismo minuto enviar diez solicitudes que cumplan las demás validaciones. | Hasta la décima no se rechaza por frecuencia. |
| 2 | Enviar una undécima solicitud en el mismo minuto. | Se rechaza por exceso de solicitudes. |
| 3 | Consultar el efecto de la undécima. | No se crea un préstamo por el intento adicional. |

**Estado final previsto:** No se crea un préstamo por el intento adicional.

No ejecutado. Si falta el mecanismo autorizado para ejecutar o verificar, registrar bloqueo cuando se intente la corrida.
