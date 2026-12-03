# PRE-DEV-005 · Impedir devolución sin autorización

[Matriz y datos](../../Matriz_y_datos.md) · [Script SCR-PRE-DEV-005](../2.5_Scripts_de_prueba/SCR-PRE-DEV-005.md) · [Ficha HU-020](../../Ficha_original.md)

| Elemento | Contenido |
|---|---|
| Objetivo | Impedir devolución sin autorización. |
| Criterio o condición | CA-HU-020-05 |
| Escenario | ESC-PRE-DEV-005 |
| Técnica | Caja negra; estados y perfiles o comprobación de calidad según el criterio |
| Datos y precondiciones | D-005: P-05 activo y E-05 ocupado; un usuario U-05 y una variante sin sesión, en datos aislados. |
| Acción | Intentar devolver un préstamo con rol usuario y repetir sin sesión con datos aislados. |
| Resultado esperado | Sin perfil autorizado o sin sesión se impide la operación sin modificar el préstamo ni el dispositivo. |
| Estado | Diseño por revisar; no ejecutado. |

Preparación de datos, ambiente y mecanismos de prueba por confirmar. No se infieren rutas, códigos de respuesta o mensajes textuales.
