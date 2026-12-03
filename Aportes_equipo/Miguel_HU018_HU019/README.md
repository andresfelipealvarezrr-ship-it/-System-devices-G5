# Aportes de Miguel: HU-018 y HU-019

Estos archivos conservan el contenido de la rama `feature/proceso-pruebas-hu018-hu019` como material de consulta. La rama y sus PR originales siguen disponibles; esta copia no sustituye su autoría ni representa una revisión aprobada.

## Pregunta abierta: HU-018

En el análisis de Miguel, el caso CP-018-02 plantea que el servicio rechace o fuerce la identidad cuando un usuario envía otro beneficiario. La ficha original distingue dos reglas: el rol usuario no puede solicitar para otra persona **mediante el flujo web**, y el servicio registra el beneficiario indicado en la solicitud autenticada sin sustituirlo automáticamente. Debe aclararse con el instructor qué validación del servicio corresponde; no tratar el resultado propuesto como requisito confirmado. Afecta el caso CP-018-02 y el escenario E18-02.

La revisión debe verificar todos los escenarios contra la ficha original antes de utilizarlos.

## Contraste con el aporte del compañero

- El aporte incluye un [plan de pruebas de HU-018 y HU-019](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/blob/feature/proceso-pruebas-hu018-hu019/01_Preparacion/plan-pruebas.md), [datos propuestos para HU-018](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/blob/feature/proceso-pruebas-hu018-hu019/Datos_de_prueba.md) y su [matriz de cobertura](https://github.com/andresfelipealvarezrr-ship-it/-System-devices-G5/blob/feature/proceso-pruebas-hu018-hu019/Matriz_cobertura.md). Permanecen accesibles en la rama original y en la PR #11.
- En la propuesta consolidada, las cadenas de criterios, escenarios, datos y scripts están en las carpetas de implementación de HU-018 y HU-019. Los identificadores `CP-018-*` del aporte y `PRE-SOL-*` de la propuesta no son equivalentes automáticamente: se deben comparar por criterio y condición antes de trasladar cualquier revisión.
- No se reemplaza el reparto del equipo de cuatro por el texto de dos integrantes presente en la PR #11. La distribución definitiva y la autoría real requieren acuerdo del equipo.
- La aprobación recibida por la PR #11 aplica a la versión examinada en esa PR; no implica la aprobación de los documentos posteriores de la propuesta consolidada.
