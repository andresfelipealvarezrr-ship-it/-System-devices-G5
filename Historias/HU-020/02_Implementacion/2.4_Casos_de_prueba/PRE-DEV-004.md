# PRE-DEV-004 · Rechazar un préstamo inexistente

[Matriz y datos](../../Matriz_y_datos.md) · [Script SCR-PRE-DEV-004](../2.5_Scripts_de_prueba/SCR-PRE-DEV-004.md) · [Ficha HU-020](../../Ficha_original.md)

| Elemento | Contenido |
|---|---|
| Objetivo | Rechazar un préstamo inexistente. |
| Criterio o condición | CA-HU-020-04 |
| Escenario | ESC-PRE-DEV-004 |
| Técnica | Caja negra; estados y perfiles o comprobación de calidad según el criterio |
| Datos y precondiciones | D-004: S-01 autorizado; P-404 inexistente; P-04 y E-04 existentes como control. |
| Acción | Intentar devolver P-404, que no existe, y revisar los registros de control. |
| Resultado esperado | No se modifican el préstamo de control ni la disponibilidad del equipo. |
| Estado | Diseño por revisar; no ejecutado. |

Preparación de datos, ambiente y mecanismos de prueba por confirmar. No se infieren rutas, códigos de respuesta o mensajes textuales.
