# Audio — Ecos del Umbral

**Objetivo:** reforzar atmósfera de misterio + validar acciones del jugador sin romper la narrativa ambiental.  
**Regla:** audio sutil, con picos cortos solo en interacciones/cambios persistentes.

---

## 1) Dirección de Audio (Mood & Referencias)

### 1.1 Música (BGM)
- **Estilo:** ambiental, minimalista, tempo lento (60–80 BPM), pocos instrumentos.
- **Textura:** pads suaves, drones, piano/teclas muy ligeras, “tape noise” o grano sutil.
- **Estructura:** loops largos (1:30–3:00) con variación leve para evitar fatiga.
- **Intensidad:** baja constante; sube ligeramente cuando ocurre un “recuerdo” o cambio del entorno.

### 1.2 Sonido Ambiental (Ambience)
- **Capa base:** viento leve, hojas, crujidos de ramas, hum distante (según zona).
- **Capa reactiva:** sonidos cortos al acercarse a elementos clave (muy sutiles).

---

## 2) Lista de Música (mínimo viable)

| ID | Track | Uso | Duración sugerida | Notas |
|---|---|---|---:|---|
| BGM-001 | Umbral (Plaza) | Zona 1 / tutorial atmosférico | 2:00 | Misterio suave, “espacio” |
| BGM-002 | Faroles (Pasillo) | Zona 2 / secuencia A→B | 2:30 | Pulsos leves + tensión ligera |
| BGM-003 | Ceniza (Patio) | Zona 3 / cierre de arco corto | 2:30 | Más vacío, melancólico |
| BGM-004 | Recuerdo (stinger) | Evento “recuerdo desbloqueado” | 2–4s | No loop, impacto corto |

---

## 3) Lista de SFX (mínimo viable)

### 3.1 UI (feedback corto)
| ID | SFX | Trigger | Propósito | Notas |
|---|---|---|---|---|
| UI-001 | Hover/Focus | Selección/énfasis UI | Confirmación suave | Muy corto |
| UI-002 | Confirm | Enter / aceptar | Validación | No agresivo |
| UI-003 | Cancel | Esc / cerrar | Cierre | Timbre bajo |
| UI-004 | Notif | “Recuerdo desbloqueado” | Énfasis | Similar a stinger |

### 3.2 Movimiento y Mundo
| ID | SFX | Trigger | Propósito | Notas |
|---|---|---|---|---|
| WLD-001 | Footstep soft | Movimiento del jugador | Presencia | Variantes (2–4) |
| WLD-002 | Grass/Stone | Según tileset | Coherencia | Si aplica, opcional |
| WLD-003 | Door/Transition | Cambio de zona | Cierre/avance | Con reverb leve |

### 3.3 Interacción y Narrativa
| ID | SFX | Trigger | Propósito | Notas |
|---|---|---|---|---|
| INT-001 | Prompt appear | Aparece “E Interactuar” | Señalización | Muy sutil |
| INT-002 | Interact (generic) | Presiona E | Confirmación | Corto |
| INT-003 | Echo/Memory | Interacción clave (eco/estatua) | Marca narrativa | “etéreo”, suave |
| INT-004 | World change | Flag cambia entorno | Consecuencia persistente | Subgrave leve + brillo |
| INT-005 | Dialogue open | Abre diálogo | Entra a modo lectura | Corto |
| INT-006 | Dialogue next | Avanza diálogo | Ritmo | Muy ligero |
| INT-007 | Dialogue close | Cierra diálogo | Retorno | Similar a cancel |

---

## 4) Mapeo Audio ↔ Sistemas (coherencia con FSM)

- **Exploración**
  - Footsteps (WLD-001)
  - Ambience por zona (loop)
  - Prompt “E” aparece (INT-001)

- **Interacción**
  - Confirmación de interacción (INT-002)
  - Si es evento/eco: (INT-003) + posible stinger (BGM-004)

- **Diálogo**
  - Abrir (INT-005)
  - Avanzar (INT-006)
  - Cerrar (INT-007 / UI-003)

- **Transición**
  - Puerta/carga (WLD-003)
  - “World change” si hay cambios persistentes (INT-004)

---

## 5) Reglas de Mezcla (mixing) y Calidad

- Mantener **volumen BGM bajo** (no competir con diálogo/UI).
- SFX cortos y claros; evitar saturación o sonidos “arcade”.
- Variar footsteps para evitar repetición.
- Stingers (recuerdo/cambio) **muy cortos** y con caída rápida.
- Preferir sonidos en mono/centro para UI; ambientes en estéreo suave.

---

## 6) Convención de Archivos y Carpetas (sugerida)

Proyecto/Audio/
- `audio.md`
- `bgm/`
  - `BGM-001_umbra_plaza.ogg`
  - `BGM-002_faroles.ogg`
  - `BGM-003_ceniza.ogg`
  - `BGM-004_recuerdo_stinger.ogg`
- `sfx/`
  - `UI-001_hover.ogg`
  - `UI-002_confirm.ogg`
  - `UI-003_cancel.ogg`
  - `WLD-001_footstep_01.ogg` ...
  - `INT-003_echo_memory.ogg`
  - `INT-004_world_change.ogg`

> Nota: Formato recomendado: **.ogg** (ligero y común en motores 2D).

---

## 7) Checklist de Entrega (Audio)

- [ ] Lista de música (mín. 3 loops + 1 stinger)
- [ ] Lista de SFX (UI + mundo + interacción)
- [ ] Mapeo con FSM (exploración/interacción/diálogo/transición)
- [ ] Convención de nombres y carpetas definida
s