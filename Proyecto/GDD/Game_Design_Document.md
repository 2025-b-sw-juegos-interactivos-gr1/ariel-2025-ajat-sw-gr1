# GAME DESIGN DOCUMENT (GDD)

## Ecos del Umbral

**Versión:** 1.1  
**Fecha:** 1 / 26 / 2026  
**Autor:** Ariel Justin Amaguaña Toapanta  
**Curso/Proyecto:** Proyecto 02 – Diseño de Videojuegos, Arquitectura y Análisis

---

## Changelog (Documento Vivo)

| Versión | Fecha      | Cambio                                                                                                                                                                                    |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.1     | 2026-01-26 | Versión base del GDD: pilares, MDA, loop, sistemas, narrativa, niveles, arquitectura conceptual y planificación inicial.                                                                  |
| 1.2     | Por definir | Planeado: simplificar la estructura de zonas y eliminar puzzles secundarios; mejorar tabla de flags; agregar wireframes de UI, moodboard visual y guía de audio/SFX.                     |
| 1.3     | Por definir | Planeado: ajustar la progresión narrativa para mayor claridad; detallar criterios de aceptación de user stories; agregar diagrama UML de clases y casos de uso.                          |

---

## 1. Resumen del Proyecto

**Ecos del Umbral** es un RPG 2D con vista superior (top-down) centrado en exploración narrativa y descubrimiento ambiental. El jugador recorre zonas pequeñas y controladas de un mundo detenido en el tiempo. A través de la interacción con objetos y personajes “eco”, el jugador reconstruye eventos del pasado y provoca cambios persistentes en el entorno. El juego prioriza la curiosidad, el misterio y la reflexión por encima del combate tradicional.

---

## 2. Ficha Técnica

| Campo                   | Valor                                                               |
| ----------------------- | ------------------------------------------------------------------- |
| Título                  | Ecos del Umbral                                                     |
| Género                  | RPG 2D Top-Down (Exploración narrativa)                             |
| Plataforma              | PC (Windows / Linux)                                                |
| Público objetivo        | Jugadores casuales, estudiantes, 12+                                |
| Experiencia buscada     | Descubrimiento, misterio, narrativa ambiental, reflexión            |
| Diferenciador           | Progresión por eventos/recuerdos con cambios persistentes del mundo |
| Motor sugerido (futuro) | Godot (2D)                                                          |
| Input principal         | Teclado (WASD + tecla de acción)                                    |

---

## 3. Visión de Diseño y Pilares del Juego

### 3.1 Visión General

El juego busca una experiencia introspectiva y accesible, donde el jugador interpreta el mundo como un rompecabezas narrativo. El progreso no se mide en estadísticas sino en comprensión: cada interacción revela información y produce transformaciones visibles que validan la exploración.

### 3.2 Pilares de Diseño

**Pilar 1: Narrativa Ambiental**  
La historia se comunica principalmente mediante el entorno, su estado y sus cambios. Se evita la exposición directa excesiva y las cinemáticas extensas. El jugador reconstruye lo ocurrido a partir de fragmentos.

**Pilar 2: Exploración Significativa**  
Cada zona debe contener información relevante (pistas, ecos, cambios). No existen áreas “de relleno”. La guía al jugador ocurre por composición del escenario y señales visuales/sonoras sutiles.

**Pilar 3: Consecuencias Persistentes**  
Las acciones del jugador modifican el estado del mundo de forma clara. Los cambios deben sentirse permanentes y observables, reforzando la percepción de impacto.

**Pilar 4: Simplicidad Mecánica, Profundidad Experiencial**  
El set de acciones es reducido para facilitar accesibilidad e implementación, pero las combinaciones (explorar → interactuar → cambio → reinterpretar) generan profundidad emocional.

---

## 4. Análisis MDA (Mechanics – Dynamics – Aesthetics)

### 4.1 Tabla de MDA Conectado

| Aesthetics (Emoción) | Dynamics (Comportamiento)                | Mechanics (Reglas)                                        |
| -------------------- | ---------------------------------------- | --------------------------------------------------------- |
| Descubrimiento       | Exploración guiada por curiosidad        | Movimiento 4 direcciones + zonas compactas                |
| Misterio             | Interpretación de pistas fragmentadas    | Diálogos breves + info parcial                            |
| Narrativa            | Reconstrucción de eventos por fragmentos | Sistema de ecos (NPC/objeto) + triggers                   |
| Reflexión            | Decisiones pequeñas con impacto visible  | Estados persistentes del mundo (flags) + cambios visuales |

### 4.2 Aesthetics (Experiencia del Jugador)

El diseño busca provocar:

- **Descubrimiento**: el jugador siente que cada interacción aporta contexto real.
- **Misterio**: la información no está completa, lo que incentiva exploración.
- **Narrativa**: la historia se arma por deducción y observación.
- **Reflexión**: el jugador observa consecuencias persistentes de sus acciones.

### 4.3 Dynamics (Comportamiento Emergente)

- El jugador explora y detecta elementos relevantes.
- Interactúa con ecos que entregan fragmentos narrativos.
- El entorno cambia, y el jugador reinterpreta el espacio.
- El ciclo se refuerza por feedback visual/sonoro consistente.

### 4.4 Mechanics (Reglas del Sistema)

**Mecánicas principales:**

- Movimiento libre en 4 direcciones
- Interacción contextual con tecla de acción
- Diálogo simple
- Estado del mundo persistente (flags)
- Feedback visual/sonoro inmediato

**Restricciones conscientes:**

- Sin combate como sistema central
- Sin inventario complejo
- Sin economía/tienda/loot masivo

---

## 5. Loop de Juego

### 5.1 Core Game Loop

1. Explorar el entorno
2. Identificar un objeto o NPC relevante
3. Interactuar
4. Recibir información o consecuencia
5. El entorno cambia
6. Continuar explorando

### 5.2 Variaciones del Loop

- **Reinterpretación:** volver a una zona y notar cambios nuevos.
- **Secuenciación:** interacción A desbloquea interacción B.
- **Cierre de zona:** el cambio habilita salida o acceso a nueva área.

---

## 6. Sistemas de Juego (Especificación)

### 6.1 Controles

- **W/A/S/D:** Movimiento
- **E:** Interacción
- **Enter/Esc (opcional):** Confirmar/cerrar diálogo (si se decide)

### 6.2 Tabla de Sistemas (para implementación futura)

| Sistema              | Objetivo          | Entrada               | Salida / Feedback           | Datos afectados     |
| -------------------- | ----------------- | --------------------- | --------------------------- | ------------------- |
| Movimiento           | Navegación        | WASD                  | Animación de caminar        | Posición            |
| Interacción          | Activar ecos      | E cerca de objeto/NPC | Sonido + highlight + evento | Flags               |
| Diálogo              | Entrega narrativa | E/Enter               | Caja de texto + SFX         | Flags, estado NPC   |
| Estado del mundo     | Persistencia      | Triggers              | Cambios visuales            | Flags persistentes  |
| Progresión narrativa | Avance sin stats  | Eventos               | “Recuerdo” desbloqueado     | Flags + desbloqueos |

### 6.3 Sistema de Interacción (Detalle)

- Interacción solo dentro de un rango definido.
- Al iniciar interacción: se bloquea movimiento.
- Resultado posible: diálogo / evento / cambio del entorno.
- La interacción puede ser única o repetible según estado del mundo.

### 6.4 Sistema de Progresión (Detalle)

- El progreso se basa en **recuerdos desbloqueados** (eventos).
- Cada recuerdo puede:
  - desbloquear nuevos diálogos, o
  - modificar el entorno, o
  - habilitar rutas.

---

## 7. Narrativa y Mundo

### 7.1 Premisa

El mundo está atrapado en repetición temporal. Los ecos son fragmentos de memoria anclados a lugares y seres. El jugador puede interactuar con estos ecos, provocando cambios mínimos que revelan qué ocurrió y por qué el mundo permanece detenido.

### 7.2 Tipo de Narrativa

Narrativa ambiental y fragmentada. La historia no se cuenta de forma lineal; se reconstruye mediante pistas y cambios persistentes.

### 7.3 Temas

Memoria, repetición, identidad, consecuencia.

### 7.4 Personajes

- **El Viajero:** protagonista sin memoria; rol de observador y activador de ecos.
- **Ecos:** NPCs o entidades ancladas; repiten acciones/frases hasta activar un recuerdo.

---

## 8. Diseño de Niveles

### 8.1 Principios de Level Design

- Zonas pequeñas y legibles.
- Cada zona incluye: objetivo sugerido + interacción clave + cambio visible.
- La guía al jugador se da por composición del escenario.

### 8.2 Estructura típica de una zona

1. Entrada (orientación)
2. Exploración (pistas)
3. Interacción clave (eco/objeto)
4. Cambio del entorno
5. Ruta nueva o salida

### 8.3 Progresión de dificultad

La dificultad crece por:

- Pistas más sutiles
- Mayor necesidad de observación
- Consecuencias más relevantes (cambios más notorios)

### 8.4 Tabla de Zonas (mínimo 3)

| Zona               | Objetivo narrativo            | Interacción clave    | Consecuencia visible                  |
| ------------------ | ----------------------------- | -------------------- | ------------------------------------- |
| Plaza del Umbral   | Presentar ecos y reglas       | Estatua central      | Cambio de iluminación + eco nuevo     |
| Pasillo de Faroles | Introducir secuencia A→B      | Farol apagado        | Se activa ruta/puerta y nuevo diálogo |
| Patio de Ceniza    | Cerrar un fragmento narrativo | Banco/objeto memoria | Cambia ambiente (audio/niebla/paleta) |

---

## 9. Arte, Audio y UI/UX

### 9.1 Dirección artística

Pixel art 2D con paleta apagada y contrastes controlados para destacar interactivos sin romper la atmósfera.

### 9.2 Paleta y atmósfera

- Colores fríos y neutros predominantes
- Contrastes puntuales para elementos interactivos
- Escenarios sobrios, con “silencio visual”

### 9.3 Audio

- Música ambiental suave
- SFX de interacción (confirmación, eco, cambio)
- El sonido funciona como validación de progreso
- Entregables relacionados: moodboard visual (dirección de atmósfera) y guía de audio con lista de SFX y tono musical para coherencia de feedback.

### 9.4 UI/UX (Wireframes descritos)

- Indicador contextual de interacción (“E” aparece cerca del elemento)
- Caja de diálogo inferior (nombre + texto)
- Notificación breve al desbloquear un “recuerdo”

---

## 10. Arquitectura de Software (Diseño Conceptual)

### 10.1 Componentes principales

- Player
- NPC
- Interactable
- GameManager (estado global y flags)

### 10.2 Responsabilidades (tabla)

| Componente   | Responsabilidad principal                                     |
| ------------ | ------------------------------------------------------------- |
| Player       | Movimiento, detección de rango, iniciar interacción           |
| Interactable | Definir qué ocurre al interactuar (evento/diálogo/cambio)     |
| NPC          | Diálogo por estado, respuesta a flags                         |
| GameManager  | Almacenar flags, coordinar cambios persistentes, transiciones |

### 10.3 Patrones de diseño

- **Singleton:** GameManager centraliza estado global.
- **Observer/Signals:** desacopla eventos de consecuencias.
- **State Machine:** controla estados (explorar / interactuar / diálogo / transición).

### 10.4 Persistencia de datos

El progreso se guarda como conjunto de flags/estados. La estructura se mantiene simple para facilitar guardado/carga.

---

## 11. Alcance y Restricciones

### 11.1 Fuera de alcance (non-scope)

- Combate avanzado
- Inventario complejo
- Mundo abierto grande
- IA de enemigos avanzada

---

## 12. Anexos

### Anexo A: Diccionario de Flags (mínimo inicial)

| Flag                   | Se activa cuando        | Resultado                         |
| ---------------------- | ----------------------- | --------------------------------- |
| plaza_estatua_activada | Interactuar con estatua | Cambia iluminación + habilita eco |
| farol_activado         | Activar farol           | Ruta desbloqueada                 |
| recuerdo_1_obtenido    | Finalizar diálogo clave | Nuevos diálogos                   |
| patio_evento_ceniza    | Activar objeto memoria  | Cambia ambiente/estado            |

### Anexo B: Máquina de Estados del Jugador (FSM)

- **Exploración**: movimiento activo
- **Interacción**: bloqueo de movimiento + evaluación de evento
- **Diálogo**: UI activa, espera confirmación
- **Transición**: cambio de zona o cambio de estado global

**Reglas principales:**

- Exploración → Interacción si hay objetivo en rango y se presiona E
- Interacción → Diálogo si el objetivo tiene diálogo
- Diálogo → Exploración al cerrar
- Exploración/Diálogo → Transición si se activa salida o evento

### Anexo C: Lista de Assets (mínimo)

- **Sprites:** jugador (idle/caminar), NPC eco, objetos interactivos
- **Tileset:** suelo, paredes, faroles, estatua, banco
- **UI:** caja de diálogo, indicador “E”, notificación “recuerdo”
- **Audio:** SFX interacción, SFX eco, música ambiental

### Anexo D: Tabla de Interactables (Especificación)

| ID Interactable       | Tipo                 | Ubicación/Zona     | Condición de activación                                    | Acción/Salida (UI/Audio)                   | Efecto en el mundo (flags/estado)                                     | Repetible |
| --------------------- | -------------------- | ------------------ | ---------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------- | --------- |
| INT-001_EstatuaUmbral | Objeto clave         | Plaza del Umbral   | Jugador en rango + tecla E                                 | Diálogo breve + SFX “eco” + cambio visual  | Activa `plaza_estatua_activada`; cambia iluminación; habilita NPC eco | No        |
| INT-002_FarolApagado  | Objeto/puzzle ligero | Pasillo de Faroles | Jugador en rango + tecla E + `plaza_estatua_activada=true` | SFX “encendido” + brillo/animación         | Activa `farol_activado`; habilita ruta/puerta                         | No        |
| INT-003_BancoMemoria  | Objeto de memoria    | Patio de Ceniza    | Jugador en rango + tecla E + `farol_activado=true`         | Texto “Recuerdo fijado” + SFX confirmación | Activa `patio_evento_ceniza`; cambia ambiente (paleta/niebla/sonido)  | No        |
| INT-004_PlacaRota     | Objeto de pista      | Plaza del Umbral   | Jugador en rango + tecla E                                 | Mensaje corto (pista) + SFX ligero         | No cambia flags; agrega contexto narrativo                            | Sí        |
| INT-005_PuertaNorte   | Puerta/ruta          | Pasillo de Faroles | Jugador en rango + tecla E + `farol_activado=true`         | SFX puerta + transición                    | Activa `puerta_norte_abierta`; permite cambio de zona                 | Sí        |

---

### Anexo E: Tabla de Diálogos Clave (Narrativa + Flags)

| ID Diálogo           | NPC/Objeto      | Momento/Trigger                  | Intención narrativa             | Resumen del contenido                                   | Flag/Estado que activa        | Consecuencia visible                            |
| -------------------- | --------------- | -------------------------------- | ------------------------------- | ------------------------------------------------------- | ----------------------------- | ----------------------------------------------- |
| DLG-001_Estatua      | Estatua central | Al interactuar con INT-001       | Presentar el concepto de “ecos” | El mundo “recuerda” y el viajero percibe una repetición | `plaza_estatua_activada=true` | Cambio de iluminación + aparece eco en la plaza |
| DLG-002_EcoGuardia   | Eco (NPC)       | Si `plaza_estatua_activada=true` | Dar pista del siguiente paso    | Menciona faroles apagados y “la ruta que no existe”     | `recuerdo_1_obtenido=true`    | Se resalta/activa el farol apagado (INT-002)    |
| DLG-003_Farol        | Farol apagado   | Al interactuar con INT-002       | Confirmar progreso y abrir ruta | “La luz fija un fragmento” (mensaje corto)              | `farol_activado=true`         | Puerta/ruta se habilita; cambio visual de farol |
| DLG-004_Banco        | Banco memoria   | Al interactuar con INT-003       | Cierre de arco corto            | El viajero recupera una pieza de identidad (fragmento)  | `patio_evento_ceniza=true`    | Cambio de ambiente (audio/niebla/paleta)        |
| DLG-005_EcoFinalZona | Eco (NPC)       | Si `patio_evento_ceniza=true`    | Recontextualizar lo visto       | Frase que conecta fragmentos y sugiere continuidad      | `recuerdo_2_obtenido=true`    | Nuevo diálogo en plaza o acceso a nueva zona    |

### Anexo F: Referencias de Gestión (EP-07)

La planificación, roadmap y control de calidad se mantienen fuera del GDD para evitar duplicación. Consultar:
- Plan general y backlog: `Metodologia/Planificacion.md`
- Roadmap oficial de sprints: `Metodologia/roadmap.md`
- Protocolo de QA y pruebas: `Metodologia/qa-testing.md`
