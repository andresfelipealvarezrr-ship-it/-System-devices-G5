# PRE-DEV-008 · Comprobar fecha de devolución en dos zonas

[Matriz y datos](../../Matriz_y_datos.md) · [Script SCR-PRE-DEV-008](../2.5_Scripts_de_prueba/SCR-PRE-DEV-008.md) · [Ficha HU-020](../../Ficha_original.md)

| Elemento | Contenido |
|---|---|
| Objetivo | Comprobar fecha de devolución en dos zonas. |
| Criterio o condición | RNF-007 / CC-013 |
| Escenario | ESC-PRE-DEV-008 |
| Técnica | Caja negra; estados y perfiles o comprobación de calidad según el criterio |
| Datos y precondiciones | D-008: P-08 devuelto; instante ficticio del servicio 2026-12-02T15:00:00Z; acceso al valor original y dos zonas. |
| Acción | Consultar la fecha de devolución en dos zonas horarias y compararla con el instante registrado. |
| Resultado esperado | Las dos presentaciones en español corresponden a la hora local y representan el mismo instante del servicio. |
| Estado | Diseño por revisar; no ejecutado. |

Preparación de datos, ambiente y mecanismos de prueba por confirmar. No se infieren rutas, códigos de respuesta o mensajes textuales.
