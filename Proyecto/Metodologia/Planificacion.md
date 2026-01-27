# Planificación y Gestión (Project Management)

## Ecos del Umbral — Proyecto 02

**Metodología:** Ágil (Scrum ligero / Kanban)  
**Herramienta sugerida:** GitHub Projects (tablero) + Issues  
**Objetivo:** Evidenciar organización del trabajo mediante Épicas, User Stories, tareas e estimaciones.

**Evidencias esperadas (por Issue o User Story)**

- Descripción clara del objetivo y alcance.
- Captura o enlace al entregable asociado (documento, diagrama, mockup).
- Checklist de tareas marcadas y responsable asignado.
- Nota de validación o comentario de revisión.

**Definition of Done general**

- Criterios de aceptación cumplidos y revisados.
- Evidencia adjunta y accesible (GitHub Issue/PR/archivo en `docs`).
- Sin pendientes críticos ni severidades altas abiertas.
- Actualización del estado en el tablero (pasado a Review/Done con fecha).

---

## 1. Tablero (GitHub Projects) — Configuración sugerida

### 1.1 Columnas

- Backlog
- Ready
- In Progress
- Review
- Done

### 1.2 Labels sugeridos

- `documentation`
- `design`
- `architecture`
- `art-ui`
- `audio`
- `management`
- `priority:high`
- `priority:medium`
- `priority:low`

### 1.3 Reglas simples de trabajo

- Todo trabajo debe estar en un Issue.
- Un Issue debe tener: descripción, checklist, estimación.
- Para pasar a “Review” debe tener evidencia (captura, link, diagrama, archivo).

---

## 2. Épicas (Epic Map)

| ID    | Épica                                   | Objetivo                                                         |
| ----- | --------------------------------------- | ---------------------------------------------------------------- |
| EP-01 | Investigación y Concepto                | Definir alcance, referencias y documento base del juego          |
| EP-02 | Diseño MDA y Core Loop                  | Fundamentar el juego con MDA y diseñar loop/sistemas principales |
| EP-03 | Narrativa, Mundo y Niveles              | Definir historia, personajes y estructura de zonas               |
| EP-04 | Arquitectura Técnica (UML + Patrones)   | Diseñar la arquitectura sin implementación, con UML y patrones   |
| EP-05 | Arte, Audio y UI Mockups                | Definir dirección visual/sonora, wireframes y referencias        |
| EP-06 | Consolidación del Repositorio y Entrega | Ordenar documentación, README y evidencias para evaluación       |

---

## 3. Backlog (User Stories + Tareas + Estimaciones)

> Convención de estimación: horas (h).  
> Total sugerido para el proyecto: 22–35h (según profundidad).

---

# EP-01 — Investigación y Concepto

## US-01.1 — Definir visión del juego

**Como** equipo de diseño, **quiero** definir la visión, pilares y alcance del juego, **para** asegurar coherencia en todo el documento.

**Criterios de aceptación**

- Visión general escrita (1–2 párrafos)
- 4 pilares definidos y explicados
- Alcance y restricciones claras (non-scope)

**Tareas**

- [ ] TSK-01.1.1 Redactar visión y pilares (2h)
- [ ] TSK-01.1.2 Definir non-scope y restricciones (1h)
- [ ] TSK-01.1.3 Revisar consistencia con MDA (1h)

## US-01.2 — Establecer referencias e inspiración

**Como** diseñador, **quiero** documentar referencias visuales y de diseño, **para** justificar decisiones del proyecto.

**Criterios de aceptación**

- Lista de 3–6 referentes (juegos/obras) con “qué aporta cada uno”
- Moodboard inicial (visual)

**Tareas**

- [ ] TSK-01.2.1 Documentar referentes e inspiración (1h)
- [ ] TSK-01.2.2 Crear moodboard inicial (2h)

---

# EP-02 — Diseño MDA y Core Loop

## US-02.1 — Construir análisis MDA formal

**Como** diseñador, **quiero** definir Mechanics/Dynamics/Aesthetics, **para** justificar la experiencia del jugador.

**Criterios de aceptación**

- Sección MDA explícita en el GDD
- Tabla MDA conectando A↔D↔M
- 2–3 ejemplos de dinámicas emergentes

**Tareas**

- [ ] TSK-02.1.1 Redactar Aesthetics (1h)
- [ ] TSK-02.1.2 Redactar Dynamics con ejemplos (2h)
- [ ] TSK-02.1.3 Definir Mechanics y restricciones (1h)
- [ ] TSK-02.1.4 Crear tabla MDA conectada (1h)

## US-02.2 — Definir core loop y variaciones

**Como** diseñador, **quiero** definir el loop principal y variaciones, **para** mantener una progresión clara.

**Criterios de aceptación**

- Core loop en pasos
- Variaciones (reinterpretación, secuenciación, cierre de zona)
- Conexión explícita con progresión narrativa

**Tareas**

- [ ] TSK-02.2.1 Redactar core loop (1h)
- [ ] TSK-02.2.2 Documentar variaciones del loop (1h)

## US-02.3 — Especificar sistemas de juego

**Como** diseñador técnico, **quiero** documentar sistemas (interacción, diálogo, estado mundo), **para** facilitar implementación posterior.

**Criterios de aceptación**

- Tabla de sistemas (entrada/salida/datos)
- Tabla de interactables (ID, condición, efecto, flags)
- Diccionario de flags inicial

**Tareas**

- [ ] TSK-02.3.1 Crear tabla de sistemas (2h)
- [ ] TSK-02.3.2 Crear diccionario de flags (1–2h)
- [ ] TSK-02.3.3 Definir tabla de interactables (2h)
- [ ] TSK-02.3.4 Definir tabla de diálogos clave (2h)

---

# EP-03 — Narrativa, Mundo y Niveles

## US-03.1 — Definir premisa y estructura narrativa

**Como** diseñador narrativo, **quiero** definir premisa, temas y tipo de narrativa, **para** sostener la experiencia de misterio.

**Criterios de aceptación**

- Premisa clara
- Tipo de narrativa (ambiental/fragmentada)
- Temas (memoria, repetición, identidad, consecuencia)

**Tareas**

- [ ] TSK-03.1.1 Redactar premisa y tipo narrativa (1h)
- [ ] TSK-03.1.2 Definir temas y tono (1h)

## US-03.2 — Definir personajes y roles

**Como** diseñador, **quiero** definir personajes principales, **para** soportar los ecos como sistema narrativo.

**Criterios de aceptación**

- Perfil del Viajero
- 2–3 ecos (NPC) con propósito narrativo
- Relación NPC ↔ flags/diálogos

**Tareas**

- [ ] TSK-03.2.1 Definir Viajero (0.5h)
- [ ] TSK-03.2.2 Definir 2–3 NPC ecos (2h)
- [ ] TSK-03.2.3 Vincular NPC a diálogos/flags (1h)

## US-03.3 — Diseñar niveles y progresión por zonas

**Como** level designer, **quiero** definir zonas y objetivos, **para** estructurar el avance del jugador.

**Criterios de aceptación**

- 3 zonas definidas (mínimo)
- Objetivo narrativo + interacción clave + consecuencia visible por zona
- Progresión de dificultad descrita

**Tareas**

- [ ] TSK-03.3.1 Definir tabla de zonas (1h)
- [ ] TSK-03.3.2 Describir estructura típica de una zona (1h)
- [ ] TSK-03.3.3 Documentar progresión de dificultad (1h)

---

# EP-04 — Arquitectura Técnica (UML + Patrones)

## US-04.1 — Definir modelo conceptual de clases

**Como** ingeniero, **quiero** modelar clases conceptuales, **para** clarificar responsabilidades y relaciones.

**Criterios de aceptación**

- Lista de clases y responsabilidades (Player, NPC, Interactable, GameManager)
- Relaciones (asociación/herencia si aplica)
- Documento/export de UML de clases (imagen o archivo fuente)

**Tareas**

- [ ] TSK-04.1.1 Especificar responsabilidades por clase (1h)
- [ ] TSK-04.1.2 Crear UML de clases (2h)

## US-04.2 — Definir casos de uso del sistema

**Como** ingeniero, **quiero** un diagrama de casos de uso, **para** representar interacción jugador-sistema.

**Criterios de aceptación**

- Actores identificados (Jugador)
- Casos de uso (Explorar, Interactuar, Leer diálogo, Activar evento, Cambiar zona)
- UML exportado

**Tareas**

- [ ] TSK-04.2.1 Listar casos de uso (1h)
- [ ] TSK-04.2.2 Crear UML de casos de uso (1.5h)

## US-04.3 — Definir máquina de estados (FSM)

**Como** ingeniero, **quiero** un diagrama de estados, **para** definir flujo de interacción y UI.

**Criterios de aceptación**

- Estados: Exploración, Interacción, Diálogo, Transición
- Transiciones con condiciones
- Diagrama exportado

**Tareas**

- [ ] TSK-04.3.1 Definir estados y transiciones (1h)
- [ ] TSK-04.3.2 Crear diagrama de estados (1.5h)

## US-04.4 — Justificar patrones y stack propuesto

**Como** ingeniero, **quiero** justificar patrones y stack, **para** demostrar decisiones técnicas.

**Criterios de aceptación**

- Patrones: Singleton, Observer/Signals, State Machine
- Stack propuesto (motor/herramientas)
- Justificación breve por decisión

**Tareas**

- [ ] TSK-04.4.1 Redactar justificación patrones (1h)
- [ ] TSK-04.4.2 Redactar stack propuesto (0.5h)

---

# EP-05 — Arte, Audio y UI Mockups

**Entregables clave:** moodboard visual final y guía de audio (lista de SFX y tono/música ambiental) para asegurar coherencia audiovisual.  
**Enlaces asociados:** `Metodologia/moodboard.md` y `Metodologia/audio-guide.md`.

## US-05.1 — Definir dirección artística

**Como** director de arte, **quiero** definir estilo visual y paleta, **para** mantener coherencia.

**Criterios de aceptación**

- Descripción del estilo (pixel art 2D, paleta apagada)
- Moodboard visual final (referencias)
- Reglas de señalización de interactables (sin romper estética)

**Tareas**

- [ ] TSK-05.1.1 Redactar dirección artística (1h)
- [ ] TSK-05.1.2 Crear moodboard visual (2h)
- [ ] TSK-05.1.3 Definir reglas visuales para interactables (1h)

## US-05.2 — Definir audio y lista de SFX

**Como** diseñador de audio, **quiero** definir música/SFX, **para** reforzar feedback y atmósfera.

**Criterios de aceptación**

- Lista mínima de SFX (interacción, eco, confirmación, transición)
- Definición de música ambiental (tono/ritmo)

**Tareas**

- [ ] TSK-05.2.1 Definir música ambiental (0.5h)
- [ ] TSK-05.2.2 Lista de SFX requeridos (1h)

## US-05.3 — Crear wireframes UI

**Como** diseñador UI, **quiero** wireframes, **para** validar pantalla y flujo.

**Criterios de aceptación**

- Wireframe HUD mínimo
- Wireframe caja de diálogo
- Notificación de “recuerdo desbloqueado”

**Tareas**

- [ ] TSK-05.3.1 Wireframe HUD (1h)
- [ ] TSK-05.3.2 Wireframe diálogo (1h)
- [ ] TSK-05.3.3 Wireframe notificación recuerdo (0.5h)

---

# EP-06 — Consolidación del Repositorio y Entrega

## US-06.1 — Organizar repo y documentación final

**Como** equipo, **quiero** estructurar el repositorio, **para** que el evaluador encuentre todo rápido.

**Criterios de aceptación**

- Estructura /docs por entregable
- README con links a GDD, management, UML, arte
- Evidencias (imágenes/export) incluidas

**Tareas**

- [ ] TSK-06.1.1 Crear estructura de carpetas /docs (0.5h)
- [ ] TSK-06.1.2 Crear README con links (1h)
- [ ] TSK-06.1.3 Verificación final (checklist) (1h)

---

## 4. Estimación Total (aprox.)

| Épica     | Rango estimado |
| --------- | -------------: |
| EP-01     |           4–6h |
| EP-02     |          8–10h |
| EP-03     |           6–8h |
| EP-04     |           7–9h |
| EP-05     |           6–8h |
| EP-06     |           2–3h |
| **Total** |     **33–44h** |

> Nota: Puedes recortar si haces moodboard y wireframes simples, y UML básico (sin exceso).

---

# EP-07 — Planificación de Sprints y QA (referencia única)

El roadmap oficial se mantiene en `Metodologia/roadmap.md` para evitar duplicación.  
Las guías de QA, plantilla de bugs y criterios de validación están en `Metodologia/qa-testing.md`.  

Para cada sprint:
- Usar el tablero de GitHub Projects como fuente de verdad.
- Vincular Issues/US con las entregas indicadas en el roadmap.
- Registrar hallazgos y validaciones en la plantilla de QA.
