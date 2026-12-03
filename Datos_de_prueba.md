# HU-018 · Datos de prueba propuestos

Responsable del aporte: Luis Miguel Montalvo. Catálogo lógico para preparar los casos de [HU-018](../../01_Preparacion/HU-018-registrar-prestamo.md). Todos los identificadores son ficticios; deben mapearse a registros no personales en un ambiente autorizado.

**Estado:** datos diseñados, no cargados ni ejecutados. No se incluyen credenciales, identificadores reales ni comandos de base de datos porque el repositorio no define un esquema ni un ambiente de prueba.

## Catálogo lógico

| Identificador | Tipo | Estado / condición | Uso previsto |
|---|---|---|---|
| U-OWN-ACTIVE | Usuario | Activo | Solicitante propio en CP-018-01 y CP-018-12. |
| U-OTHER-ACTIVE | Usuario | Activo | Beneficiario permitido para soporte/admin; identidad ajena para pruebas de rol usuario. |
| U-INACTIVE | Usuario | Inactivo | Rechazo de beneficiario en CP-018-09. |
| U-NOT-FOUND | Usuario | No existe en el ambiente | Rechazo de beneficiario en CP-018-08. |
| S-SUPPORT | Cuenta de soporte | Activa y autenticable | Asignación a U-OTHER-ACTIVE en CP-018-03. |
| A-ADMIN | Cuenta administradora | Activa y autenticable | Asignación a U-OTHER-ACTIVE en CP-018-04. |
| D-AVAILABLE-01 | Dispositivo | Disponible | Solicitud propia y selección inicial. |
| D-AVAILABLE-02 | Dispositivo | Disponible | Asignación por soporte/admin. |
| D-AVAILABLE-RACE | Dispositivo | Disponible al cargar | Competencia controlada entre dos confirmaciones. |
| D-TAKEN-01 | Dispositivo | Ocupado por préstamo previo | Rechazo de equipo ocupado. |
| D-OTHER-TYPE | Dispositivo | Disponible; tipo diferente | Comprobar filtrado local sobre resultados cargados. |
| D-NOT-FOUND | Dispositivo | No existe en el ambiente | Rechazo de identificador inexistente. |
| D-RATE-01…D-RATE-11 | Dispositivos | Disponibles y distintos | Intento del límite con once solicitudes válidas; completar pares/usuarios compatibles con las reglas del sistema. |

## Relación mínima caso-dato

| Caso | Datos sugeridos | Preparación y limpieza |
|---|---|---|
| CP-018-01 | U-OWN-ACTIVE, D-AVAILABLE-01 | Confirmar préstamo y verificar beneficiario/estado. Limpiar solo el registro creado según el procedimiento autorizado. |
| CP-018-02 | U-OWN-ACTIVE, U-OTHER-ACTIVE, D-AVAILABLE-01 | Usar la interfaz o contrato de servicio disponible para intentar alterar el beneficiario; no asumir un código de error. |
| CP-018-03 | S-SUPPORT, U-OTHER-ACTIVE, D-AVAILABLE-02 | Confirmar que el beneficiario no se sustituye por la identidad operadora. |
| CP-018-04 | A-ADMIN, U-OTHER-ACTIVE, D-AVAILABLE-02 | Repetir con rol administrador, restaurando el equipo antes del caso. |
| CP-018-05 | U-OWN-ACTIVE, D-TAKEN-01 | Verificar que no aparece un préstamo adicional. |
| CP-018-06 | U-OWN-ACTIVE, D-NOT-FOUND | Usar identificador inexistente a través del mecanismo soportado. |
| CP-018-07 | Dos sesiones permitidas, D-AVAILABLE-RACE | Cargar el equipo en ambas sesiones; confirmar secuencialmente; comprobar que solo una crea el préstamo. |
| CP-018-08 | S-SUPPORT o A-ADMIN, U-NOT-FOUND, D-AVAILABLE-02 | No debe cambiar el estado de D-AVAILABLE-02 al rechazarse. |
| CP-018-09 | S-SUPPORT o A-ADMIN, U-INACTIVE, D-AVAILABLE-02 | Confirmar rechazo al elegir o confirmar beneficiario inactivo. |
| CP-018-10 | U-OWN-ACTIVE, U-OTHER-ACTIVE, D-AVAILABLE-02 | Revisar la restricción tanto en interfaz como en la operación de registro disponible. |
| CP-018-11 | Sesión ausente/expirada, D-AVAILABLE-01 | No iniciar sesión o usar sesión expirada según el ambiente; verificar ausencia de efectos. |
| CP-018-12 | U-OWN-ACTIVE, D-AVAILABLE-01, D-OTHER-TYPE | Registrar peticiones de consulta antes y después de cambios locales al filtro. |
| CP-018-13 | Once payloads válidos y distintos equipos disponibles | Registrar marcas de tiempo; comprobar cómo implementa la aplicación la ventana y la clave del límite antes de interpretar el resultado. |
| CP-018-14 | Préstamo aceptado, persistencia habilitada, reloj/zona conocida | Reiniciar solo el servicio de pruebas; contrastar el estado persistido y la presentación de fecha. |
| CP-018-15 | Cuenta permitida, formulario y tamaños de escritorio/móvil | Comprobar navegación por teclado y etiquetas con herramientas disponibles; guardar evidencia sin datos personales. |

## Reglas de manejo de datos

1. Usar solo un ambiente aislado y registros de prueba ficticios.
2. Registrar qué datos se prepararon y cómo se restauran, antes de iniciar la ejecución.
3. No borrar ni modificar datos fuera del conjunto creado para el caso.
4. Si el ambiente no permite crear el estado previo requerido, registrar `Bloqueado` y la causa; no fabricar evidencia.
5. Confirmar con el equipo la política de reutilización de usuarios/dispositivos y el algoritmo exacto del límite de frecuencia antes de ejecutar casos de concurrencia o tasa.
