# Arquitectura de Software (Diseño Conceptual)

## Ecos del Umbral

**Versión:** 1.1  
**Fecha:** 26/01/2026  
**Autor:** Ariel Justin Amaguaña Toapanta

---

## 1. Objetivo de la arquitectura

Definir una estructura conceptual clara para un RPG 2D top-down centrado en exploración, interacción y narrativa ambiental, con cambios persistentes del mundo mediante flags. Esta arquitectura se plantea sin implementación funcional (solo diseño y análisis).

Prioridades:

- Bajo acoplamiento mediante eventos/señales
- Persistencia simple por flags
- Flujo controlado por FSM del jugador
- Contenido orientado a datos (zonas/interactuables/diálogos configurables)

---

## 2. Vista general por capas (conceptual)

### 2.1 Gameplay (Lógica de juego)

- **Player**: input, movimiento e inicio de interacción
- **Interactable / NPC / ObjectInteractable**: puntos interactivos del mundo
- **WorldEvent**: cambios persistentes activados por flags
- **Zone**: contenedor de interactuables en la zona actual

### 2.2 Coordinación (Orquestación)

- **GameManager**: estado global, flags, transiciones y aplicación de cambios del mundo
- **DialogueSystem**: UI de diálogo (abrir, avanzar, cerrar)
- **Signals/EventBus**: desacople entre interacción y consecuencias

### 2.3 Datos (Configuración)

- Definiciones de zonas, interactuables, diálogos y eventos
- Diccionario de flags

### 2.4 Persistencia

- Guardado/carga de: `flags`, `currentZoneId` y progreso mínimo

---

## 3. Componentes y responsabilidades

| Componente                   | Responsabilidad principal                                    | Entrada         | Salida/Resultado                         |
| ---------------------------- | ------------------------------------------------------------ | --------------- | ---------------------------------------- |
| **Player**                   | Movimiento, detección de interactuables, iniciar interacción | WASD/E          | Evento de interacción / cambio de estado |
| **Zone**                     | Representar la zona actual y contener interactuables         | load/unload     | Lista de interactuables activos          |
| **Interactable (abstracto)** | Punto único de interacción con condiciones/efectos           | Player + flags  | Dispara diálogo/evento/flags             |
| **NPC**                      | Interactable con diálogo condicionado por flags              | Interact        | Abre diálogo, activa flags               |
| **ObjectInteractable**       | Interactable de objeto (pista/trigger/puerta)                | Interact        | Cambios/flags/transición                 |
| **DialogueSystem**           | UI de diálogo (abrir/avanzar/cerrar)                         | dialogueId      | Cierre + flags resultantes               |
| **WorldEvent**               | Aplicar cambios persistentes al mundo                        | flags           | Modificaciones visuales/estado           |
| **GameManager**              | Flags, coordinación del mundo, transiciones, guardar/cargar  | Eventos/señales | Aplicar cambios + persistencia           |
| **Signals/EventBus**         | Desacople entre módulos                                      | emit()          | listeners ejecutan acciones              |
| **SaveSystem**               | Guardar/cargar progreso mínimo                               | flags + zona    | Restauración del estado                  |

---

## 4. Módulos sugeridos (estructura conceptual)

### 4.1 Core

- GameManager
- FlagsStore (dentro de GameManager)
- SaveSystem

### 4.2 Player

- Player
- PlayerState (FSM): EXPLORATION / INTERACTION / DIALOGUE / TRANSITION

### 4.3 World

- Zone
- WorldEvent
- ZoneLoader (conceptual)

### 4.4 Interaction

- Interactable
- NPC
- ObjectInteractable

### 4.5 UI

- DialogueSystem
- Indicador “E”, caja de diálogo, notificación “recuerdo”

---

## 5. Contratos (interfaces conceptuales)

### 5.1 Interactable

- `requiredFlags`: condiciones para poder ejecutarse
- `setFlags`: flags a activar al interactuar
- `triggerEventId`: evento del mundo a ejecutar (opcional)
- `dialogueId`: diálogo a abrir (opcional)
- `onInteract(player)`: acción principal

### 5.2 GameManager

- `getFlag(key)`
- `setFlag(key, value)`
- `applyWorldChanges()`
- `saveState()` / `loadState()`

### 5.3 DialogueSystem

- `open(dialogueId)`
- `next()`
- `close()`

---

## 6. Flujo del sistema (alineado a la FSM)

### 6.1 Flujo A — Exploración → Interacción → (Diálogo) → Exploración

1. Player está en **EXPLORATION** (movimiento activo + detección de interactuables).
2. Presiona **E** con un interactuable en rango → cambia a **INTERACTION** (bloquea movimiento).
3. `Interactable.onInteract(Player)` evalúa flags:
   - si existe `dialogueId` → abre **DialogueSystem** y pasa a **DIALOGUE**
   - si existe `triggerEventId` → activa evento y setea flags
4. Al cerrar diálogo o terminar evento → vuelve a **EXPLORATION**.

### 6.2 Flujo B — Exploración/Diálogo → Transición

1. Se cumple condición de salida (puerta/portal/flag).
2. Pasa a **TRANSITION** (bloqueo total de input).
3. GameManager carga zona, aplica cambios, devuelve control.
4. Regresa a **EXPLORATION**.

---

## 7. Flags y persistencia

El progreso se representa con datos mínimos:

- `flags`: diccionario clave-valor (boolean/string)
- `currentZoneId`: identificador de la zona actual
- (opcional) flags tipo “recuerdos” desbloqueados

Reglas:

- Un **WorldEvent** se ejecuta si sus `requiredFlags` están cumplidas.
- Al ejecutarse puede:
  - habilitar/deshabilitar interactuables
  - alterar ambiente visual/sonoro
  - desbloquear diálogos o rutas

---

## 8. Señales/Eventos (desacople)

Eventos típicos:

- `OnInteract(interactableId)`
- `OnDialogueClosed(dialogueId)`
- `OnFlagChanged(key)`
- `OnZoneChangeRequested(zoneId)`

Beneficio:

- Player, UI, mundo y persistencia reaccionan sin acoplar clases entre sí.
