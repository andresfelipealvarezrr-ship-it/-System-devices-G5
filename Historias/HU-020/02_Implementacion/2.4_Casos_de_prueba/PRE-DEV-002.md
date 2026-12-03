# PRE-DEV-002 · Devolver un préstamo vencido

[Matriz y datos](../../Matriz_y_datos.md) · [Script SCR-PRE-DEV-002](../2.5_Scripts_de_prueba/SCR-PRE-DEV-002.md) · [Ficha HU-020](../../Ficha_original.md)

| Elemento | Contenido |
|---|---|
| Objetivo | Devolver un préstamo vencido. |
| Criterio o condición | CA-HU-020-02 |
| Escenario | ESC-PRE-DEV-002 |
| Técnica | Caja negra; estados y perfiles o comprobación de calidad según el criterio |
| Datos y precondiciones | D-002: A-01 con sesión autorizada; P-02 vencido y E-02 ocupado. |
| Acción | Registrar la devolución de P-02 después de comprobar que el equipo continúa ocupado. |
| Resultado esperado | Antes de devolver, E-02 sigue ocupado mientras P-02 está vencido y no devuelto. Tras la devolución, el préstamo queda devuelto con fecha y E-02 vuelve a estar disponible. |
| Estado | Diseño por revisar; no ejecutado. |

Preparación de datos, ambiente y mecanismos de prueba por confirmar. No se infieren rutas, códigos de respuesta o mensajes textuales.
