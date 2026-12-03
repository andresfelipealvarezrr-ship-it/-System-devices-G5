# Guion de Andrés · HU-020

Usar el estado real del tablero y de la revisión el día de la presentación. La duración depende de la demostración.

## Introducción
“Me correspondió diseñar las pruebas de la historia HU-020, registrar la devolución de un dispositivo. La función permite al personal de soporte o a un administrador devolver un equipo prestado, liberar el dispositivo y conservar el historial.”

## Criterio
[Abrir la ficha](Ficha_original.md) y buscar CA-HU-020-01. “Si existe un préstamo activo y una persona autorizada selecciona Devolver, esperamos que el préstamo quede devuelto, se registre la fecha, el equipo esté disponible y se conserve el historial.”

## Trazabilidad y ejemplo
[Abrir la matriz](Matriz_y_datos.md). “La fila conecta el criterio con el escenario ESC-PRE-DEV-001, el caso PRE-DEV-001, el dato D-001 y el script SCR-PRE-DEV-001.” Abrir el [caso](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-001.md) y el [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-PRE-DEV-001.md).

“En el dato ficticio hay una persona de soporte, un préstamo activo P-01 y un equipo E-01 ocupado. Se plantea abrir el panel, seleccionar Devolver y consultar después el préstamo, historial e inventario. El resultado esperado es préstamo devuelto con fecha, historial conservado y equipo disponible.”

## Excepción
[Abrir PRE-DEV-003](02_Implementacion/2.4_Casos_de_prueba/PRE-DEV-003.md). “También diseñé el caso de un préstamo ya devuelto. Se busca comprobar que un segundo intento sea rechazado y que no cambie la fecha anterior. Debemos confirmar cómo hacer ese intento en el ambiente de prueba.”

## Calidad y estado
“La historia también requiere comprobar autorización, persistencia tras reinicio, uso en computador y móvil y presentación de la fecha. Los casos están diseñados; no se han ejecutado. La revisión del grupo 4 y las condiciones del ambiente están pendientes.” Actualizar esta frase solo si cambia el estado real.

## Preguntas que podrían hacer
- **¿Qué es un caso?** Describe qué se comprobará, con qué condiciones y cuál resultado se espera.
- **¿Qué es un script?** Son los pasos para realizar la comprobación y observar el resultado.
- **¿Qué es trazabilidad?** Es poder seguir la relación entre criterio, escenario, dato, caso y script.
- **¿Por qué el caso de devolución repetida?** Para evitar que una segunda devolución altere la fecha o los datos existentes.
- **¿Ya se probó?** No; este trabajo documenta el diseño y requiere ambiente para ejecutarlo.
