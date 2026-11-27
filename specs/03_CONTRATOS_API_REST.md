# 🔌 ESPECIFICACIÓN 03: CONTRATOS DE API REST
## PipeGil Entrenamiento Platform

---

## 1. Endpoints de Lectura y Estado

### 1.1. `GET /`
- **Descripción:** Renderiza la vista principal Single Page Application (`templates/index.html`).
- **Respuesta:** HTML (200 OK).

### 1.2. `GET /api/data`
- **Descripción:** Carga completa en paralelo de todas las colecciones desde Airtable.
- **Respuesta:**
```json
{
  "athletes": [ ... ],
  "registeredCoaches": [ ... ],
  "attendance": [ ... ],
  "sessionPlans": [ ... ],
  "physicalPlans": [ ... ],
  "evaluations": [ ... ]
}
```

---

## 2. Endpoints de Escritura y Modificación

### 2.1. `POST /api/save`
- **Descripción:** Crea o actualiza registros genéricos en Airtable (`Jugadoras`, `Staff`, etc.).
- **Body:** `{ "table": "Jugadoras", "fields": { ... }, "id": "recXXX" (opcional) }`

### 2.2. `POST /api/attendance/save`
- **Descripción:** Guarda lote masivo de asistencias para un día y categoría determinada.
- **Body:** `{ "category": "Infantil A1", "records": [ { "jugadora_id": "rec...", "fecha": "2026-11-27", "asistio": true } ] }`

### 2.3. `DELETE /api/delete/<table_name>/<record_id>`
- **Descripción:** Elimina un registro de forma permanente en Airtable.

---

## 3. Endpoints de Inteligencia Artificial

### 3.1. `POST /api/generate_ai_session`
- **Descripción:** Envía parámetros pedagógicos a Google Gemini para formular el microciclo técnico/táctico.
- **Body:** `{ "category": "Juvenil", "days": ["Lun", "Mie", "Vie"], "duration": 90, "players": 14, "objective": "..." }`
- **Respuesta:** `{ "html": "<table>...</table>" }`

### 3.2. `POST /api/generate_ai_physical`
- **Descripción:** Formula un plan de acondicionamiento físico adaptado al voleibol.
- **Body:** `{ "category": "Infantil", "duration": 60, "days": 3, "material": "...", "focus": "Potencia de salto" }`
- **Respuesta:** `{ "html": "<table>...</table>" }`
