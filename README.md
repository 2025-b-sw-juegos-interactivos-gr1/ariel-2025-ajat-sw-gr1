# Ecos del Umbral — Proyecto 02

**Segundo Bimestre — 2026**

## Descripción General

Ecos del Umbral es un RPG 2D top-down enfocado en exploración narrativa y cambios persistentes en el mundo. El jugador interactúa con personajes y objetos para reconstruir eventos del pasado y transformar el entorno. El proyecto prioriza la curiosidad, el misterio y la reflexión sobre el combate tradicional.

## Estructura del Repositorio

### Proyecto (documentación y diseño)

- `Proyecto/Arquitectura/arquitectura.md` — Diseño conceptual y arquitectura de software.
- `Proyecto/GDD/Game_Design_Document.md` — Game Design Document.
- `Proyecto/Metodologia/Planificacion.md` — Metodología ágil y gestión.
- `Proyecto/Metodologia/roadmap.md` — Roadmap oficial de sprints.
- `Proyecto/Metodologia/qa-testing.md` — Protocolo de QA y pruebas.
- `Proyecto/Arte_UI/moodboard.md` — Moodboard visual (referencias y notas de arte).
- `Proyecto/Arte_UI/wireframes.md` — Wireframes UI (3 pantallas) + imágenes.
- `Proyecto/Audio/audio-guide.md` — Guía de audio y SFX.
- `Proyecto/UML/` — Diagramas (fuentes `.puml` y exports `.png`).

### Examen (implementación posterior / vertical slice)

- `Examen/examen-video-juegos/Examen_VideoJuegos.csproj` — Proyecto principal C#.
- `Examen/examen-video-juegos/project.godot` — Configuración del motor Godot.
- `Examen/examen-video-juegos/Assets/`, `Scenes/`, `Scripts/`, `System/`, `UI/` — Recursos y lógica.

## Tecnologías Utilizadas

- **Godot 4.6** (C#)
- **.NET 8.0**
- **PlantUML** (diagramas)
- **Markdown** (documentación)

## Documentos Clave (Proyecto)

- [Game Design Document (GDD)](Proyecto/GDD/Game_Design_Document.md)
- [Arquitectura de Software](Proyecto/Arquitectura/arquitectura.md)
- [Planificación y Metodología](Proyecto/Metodologia/Planificacion.md)
- [Roadmap de Sprints](Proyecto/Metodologia/roadmap.md)
- [QA y Testing](Proyecto/Metodologia/qa-testing.md)
- [Moodboard Visual](Proyecto/ArteUI/Moodboard/moodboard.md)
- [Wireframes UI](Proyecto/ArteUI/Wireframe/Wireframe.md)
- [Guía de Audio y SFX](Proyecto/ArteUI/Audio/Audio.md)

### Diagramas UML

- Fuentes (`.puml`):
  - [Casos de Uso](Proyecto/UML/Casos_de_uso.puml)
  - [Clases](Proyecto/UML/clases.puml)
  - [Diagrama Conceptual](Proyecto/UML/diagrama_conceptual.puml)
  - [Estados FSM](Proyecto/UML/estados_fsm.puml)
- Exports (`.png`):
  - [Casos de Uso](Proyecto/UML/img/Caso_de_uso.png)
  - [Clases](Proyecto/UML/img/Clases.png)
  - [Diagrama Conceptual](Proyecto/UML/img/Conceptual.png)
  - [Estados FSM](Proyecto/UML/img/FSM.png)

## Cómo Ejecutar el Proyecto (Examen)

1. Abrir la carpeta `Examen/examen-video-juegos` en Godot 4.6.
2. Compilar y ejecutar la escena principal (`Main.tscn`).
3. Revisar los scripts en `Scripts/Main.cs` para lógica básica.

## Autor

Ariel Justin Amaguaña Toapanta

---

Para más detalles, consulta los documentos en la carpeta `Proyecto/`.
