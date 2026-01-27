# QA y Testing — Ecos del Umbral

## 1. Propósito y alcance
Establecer un proceso mínimo de aseguramiento de calidad para el prototipo/documentación del curso, enfocado en coherencia de diseño, lógica de flags y claridad de la experiencia de exploración.

## 2. Flujo de gestión de bugs
1) Reportar el hallazgo con la plantilla.  
2) Asignar severidad y responsable.  
3) Reproducir y validar en ambiente/documento actualizado.  
4) Cerrar solo con evidencia adjunta y nota de verificación.

## 3. Plantilla de Bug Report
- ID:
- Título:
- Severidad: Baja / Media / Alta / Bloqueante
- Prioridad: P1 / P2 / P3
- Entorno / versión del documento:
- Descripción:
- Pasos para reproducir:
- Resultado esperado:
- Resultado observado:
- Evidencia (captura, enlace a sección del doc, diagrama, issue):
- Estado: ToDo / InProgress / Ready for Review / Done
- Responsable:
- Fecha de detección / fecha de cierre:
- Notas de validación:

## 4. Guía de severidad y prioridad
- Bloqueante: impide continuar la revisión o invalida el entregable.
- Alta: afecta funcionalidad lógica central (flags, FSM, progresión) o criterio clave de aceptación.
- Media: inconsistencia menor de contenido, formato o trazabilidad.
- Baja: mejoras menores, estilo, typos sin impacto en criterios.

## 5. Casos mínimos de prueba (técnicos)
- Flags: cada flag documentado tiene condición de activación, efecto y visibilidad descritos de forma consistente en GDD y tablas asociadas.
- FSM jugador: estados (Exploración, Interacción, Diálogo, Transición) y transiciones están alineados entre GDD y diagrama UML; no hay transiciones huérfanas.
- Interactables: IDs, condiciones y efectos coinciden entre tabla de sistemas, diccionario de flags y diagrama de casos de uso.
- Persistencia conceptual: toda consecuencia descrita marca un flag o estado persistente; no hay “cambios” sin traza.

## 6. Casos mínimos de prueba (playtesting/documentación)
- Claridad de objetivo: cada zona indica objetivo narrativo y pista principal; el jugador puede inferir el siguiente paso sin combate ni inventario complejo.
- Feedback visible: toda interacción clave describe su feedback (visual/sonoro) y consecuencia observable.
- Progresión por recuerdos: existe secuencia A→B→C con flags ligados; no se exige grinding ni combate.
- UX/UI: indicaciones de interacción (“E”) y notificación de recuerdo están documentadas; wireframes enlazados.
- Accesibilidad narrativa: textos breves y consistentes; sin contradicciones de tono o premisa.

## 7. Evidencia requerida para cerrar un bug
- Captura o enlace al documento corregido.
- Nota de verificación (quién valida y cuándo).
- Estado actualizado en el tablero y referencia al ID del bug.
