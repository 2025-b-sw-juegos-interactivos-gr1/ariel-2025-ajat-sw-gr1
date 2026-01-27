# Wireframes UI/UX — Ecos del Umbral

---

## Wireframe 1 — Notificación de “Recuerdo desbloqueado”

![Wireframe 1](imagenes/Wireframe1.png)

**Propósito**  
Mostrar una confirmación clara de progreso narrativo (un “recuerdo”) y comunicar que el mundo cambió.

**Cuándo aparece (Trigger)**

- Al completar una interacción clave (ej. activar un farol, terminar un diálogo importante, activar un objeto de memoria).
- Cuando se activa un flag relevante (ej. `farol_activado=true`, `recuerdo_1_obtenido=true`).

**Contenido del UI**

- Título del evento: **“Recuerdo desbloqueado: <Nombre>”**
- Mensaje breve: **“El entorno ha cambiado.”**

**Comportamiento**

- Overlay centrado, temporal (auto-cierre) o con confirmación (Enter/E).
- Bloquea input de movimiento mientras está visible (para asegurar lectura).
- Al cerrar, retorna a **Exploración**.

---

## Wireframe 2 — Prompt contextual de interacción (tecla E)

![Wireframe 2](imagenes/Wireframe2.png)

**Propósito**  
Indicar al jugador que existe un elemento interactuable y cuál es la acción mínima para activarlo.

**Cuándo aparece (Trigger)**

- Cuando el jugador entra en rango de un interactuable válido (NPC/objeto).
- Opcional: solo si el interactuable cumple condiciones de flags (ej. requiere `plaza_estatua_activada=true`).

**Contenido del UI**

- Prompt lateral/inferior: **“E Interactuar”**

**Comportamiento**

- No pausa el juego: el jugador puede seguir moviéndose.
- Desaparece al salir del rango o si el interactuable deja de estar disponible.
- Si se presiona **E**, se transita a **Interacción** (y luego a **Diálogo** o evento).

---

## Wireframe 3 — Caja de diálogo (NPC/Objeto Eco)

![Wireframe 3](imagenes/Wireframe3.png)

**Propósito**  
Entregar narrativa fragmentada de forma simple, sin cinemáticas largas, y permitir que el diálogo active flags/recuerdos.

**Cuándo aparece (Trigger)**

- Al interactuar con un NPC eco u objeto que tenga diálogo (ej. Estatua, EcoGuardia, BancoMemoria).

**Contenido del UI**

- Encabezado con fuente: **“Eco / Estatua”** (o nombre del NPC/objeto)
- Texto breve del eco (1–3 líneas)
- Controles: **Enter = continuar** / **Esc = cerrar**

**Comportamiento**

- Bloquea movimiento mientras el diálogo está abierto (estado **Diálogo**).
- Enter avanza (siguiente línea o opción, si aplica).
- Esc cierra y retorna a **Exploración**.
- Al finalizar/cerrar, puede activar flags (ej. `recuerdo_1_obtenido=true`) y disparar cambios visibles del entorno.

---

## Notas de consistencia (UI)

- Estilo pixel/gris con bordes marcados para mantener atmósfera sobria.
- Textos cortos para evitar exposición excesiva.
- Feedback siempre consistente: **Prompt (E)** → **Diálogo/Evento** → **Notificación de recuerdo** (si corresponde).
