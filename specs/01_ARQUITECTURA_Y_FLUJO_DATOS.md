# 🏛️ ESPECIFICACIÓN 01: ARQUITECTURA Y FLUJO DE DATOS
## PipeGil Entrenamiento Platform

---

## 1. Visión General de la Arquitectura
**PipeGil Entrenamiento** es una plataforma integral de alto rendimiento para gestión deportiva y voleibol competitivo. La solución utiliza un modelo cliente-servidor desacoplado pero servido de forma unificada:

```
[ Navegador Web / Mobile / Tablet ]
                 │
                 ▼  (HTTP / JSON)
        [ Servidor Flask (Python 3) ]
         ├── Inyección de Plantilla (templates/index.html)
         ├── Rutas de API REST (/api/*)
         └── Orquestador Gemini AI (google-generativeai)
                 │
                 ├── Sincronización REST ──> [ Airtable DB (Cloud) ]
                 └── Inferencia LLM    ──> [ Google Gemini API ]
```

---

## 2. Componentes Clave

### 2.1. Backend (`app.py`)
- **Framework:** Flask con soporte para concurrencia multihilo (`ThreadPoolExecutor`).
- **Servidor WSGI en Producción:** Gunicorn.
- **Responsabilidades:**
  - Exponer endpoints seguros para CRUD de atletas, entrenadores, asistencias y planes.
  - Proxy con reintentos hacia Airtable REST API.
  - Conexión con Google Gemini para generación automatizada de entrenamientos tácticos y rutinas de preparación física.

### 2.2. Frontend (`templates/index.html`)
- **Tecnología:** Single Page Application (SPA) basada en JavaScript Vanilla responsivo.
- **Diseño visual:** TailwindCSS vía CDN, diseño ultramoderno con paleta índigo/esmeralda.
- **Visualización analítica:** Chart.js para perfiles biométricos y de rendimiento radar.
- **Exportación:** `html2pdf.bundle.min.js` para generación inmediata de fichas de microciclos y planes físicos.

### 2.3. Base de Datos en la Nube (Airtable)
- Base ID: `appczH8CG08DHek22`
- Tablas:
  - `Jugadoras`: Perfil físico, biométrico, categoría y datos médicos.
  - `Staff`: Entrenadores, usuarios, roles, equipos asignados y PINs.
  - `Asistencia`: Registro diario por fecha, atleta y estado.
  - `Sesiones`: Historial de planes de cancha generados.
  - `Evaluaciones`: Historial de valoraciones antropométricas y de salto.
