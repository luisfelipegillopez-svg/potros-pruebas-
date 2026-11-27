# 🧠 BANCO DE MEMORIA TÉCNICA Y DE CONTEXTO (MEMORY BANK)
# Proyecto: PipeGil Entrenamiento - Gym & Performance Edition

> **PROPÓSITO DE ESTE DOCUMENTO:**  
> Este archivo es la **fuente única de verdad (Single Source of Truth)** del proyecto. Cualquier agente de IA, desarrollador o asistente debe leer este documento antes de realizar cualquier intervención para **retomar el trabajo exactamente en el estado actual sin tener que reiniciar desde cero**.

---

## 1. 📌 Resumen Ejecutivo e Identidad
* **Nombre Oficial:** **PipeGil Entrenamiento** (anteriormente conocido en fase de staging como `potros-pruebas` / `Potros Sports`).
* **Enfoque Actual:** Plataforma de alto rendimiento deportivo, musculación y preparación física integral con **catálogo biomecánico de ejercicios en video HD** (integración MuscleWiki), generador de rutinas, control de sobrecarga progresiva y gestión atlética con IA.
* **Logotipo Oficial:** Ubicado en `static/logos/logo-pipegil.jpg` (extraído del archivo fuente provisto por el usuario `WhatsApp Image 2026-11-27 at 8.13.51 AM.jpeg`).

---

## 2. 🗂️ Rutas y Estructura del Workspace

```
C:\Users\Usuario\Desktop\pipegilentrenamiento\
├── .git/                                 # Control de versiones local conectado a GitHub
├── specs/                                # Especificaciones técnicas detalladas (01 a 08)
│   ├── 01_ARQUITECTURA_Y_FLUJO_DATOS.md  # Topología cliente/servidor y flujo de datos
│   ├── 02_MODELO_DE_DATOS_Y_ESTRUCTURAS.md # Esquema de tablas Airtable
│   ├── 03_CONTRATOS_API_REST.md          # Contratos JSON de endpoints Flask
│   ├── 04_INTERFAZ_USUARIO_Y_DISENO.md   # Diseño UI, TailwindCSS y Chart.js
│   ├── 05_MOTOR_IA_VOLEIBOL.md           # Prompts e inferencia con Google Gemini
│   ├── 06_SEGURIDAD_ROLES_Y_ACCESO.md    # Roles (SuperAdmin, SubAdmin, Coach, Parents)
│   ├── 07_SINCRONIZACION_NUBE_Y_CACHE.md # Resiliencia de datos y caché local
│   ├── 08_DESPLIEGUE_Y_ENTORNO.md        # Configuración de Render y variables .env
│   └── README.md                         # Índice de especificaciones
├── static/
│   ├── data/
│   │   └── exercises_db.json             # Base de datos JSON con 36 ejercicios y videos HD
│   └── logos/
│       ├── logo-pipegil.jpg              # Logo corporativo oficial PipeGil Entrenamiento
│       ├── logo-potros-simbolo.jpg       # Backup de logo original
│       └── logo-potros-texto.jpg         # Backup de logo original
├── templates/
│   └── index.html                        # SPA completa (TailwindCSS + Chart.js + HTML5 Video)
├── app.py                                # Servidor web Flask, API REST y orquestador IA
├── render.yaml                           # Blueprint de infraestructura para Render.com
├── requirements.txt                      # Dependencias Python de producción
├── INICIAR_LOCAL.bat                     # Script de arranque rápido con un solo clic (puerto 5000)
├── MEMORY_BANK.md                        # ESTE ARCHIVO: Memoria técnica persistente
├── BITACORA.md                           # Historial cronológico de cambios y despliegues
├── ESTADO_ACTUAL_Y_REGLAS.md             # Reglas de oro obligatorias para cambios de código
└── AGENTS.md                             # Directrices para modelos de lenguaje y agentes autónomos
```

---

## 3. 🌐 Infraestructura Cloud y Despliegue

| Componente | Proveedor / Tecnología | Detalle de Conexión |
| :--- | :--- | :--- |
| **Repositorio Remoto** | GitHub | `https://github.com/luisfelipegillopez-svg/potros-pruebas-.git` |
| **Rama Principal** | Git Branch | `main` (despliegue continuo activado en Render) |
| **Hosting Web Cloud** | Render.com | Servicio Web Blueprint: `name: pipegilentrenamiento` |
| **URL Pública en Vivo** | Render URL | [https://potros-pruebas.onrender.com](https://potros-pruebas.onrender.com) |
| **Base de Datos Cloud** | Airtable API | Base ID: `appczH8CG08DHek22` (Tablas: `Jugadoras`, `Staff`, `Asistencia`, `Evaluaciones Físicas`) |
| **Motor de IA** | Google Gemini | Generación de microciclos técnicos y preparación física adaptada |
| **Entorno Local** | Python / Windows | `http://localhost:5000` (escucha en `0.0.0.0` para acceso LAN multi-dispositivo) |

---

## 4. 🏋️‍♂️ Módulo Gym & Biblioteca de Videos MuscleWiki

### 4.1. Estructura de la Base de Datos (`static/data/exercises_db.json`)
La base contiene 36 ejercicios clasificados en los 9 grupos musculares fundamentales:
1. **Pecho:** Press de banca con barra, Flexiones, Press inclinado con mancuernas, Máquina de apertura (Pec Fly).
2. **Espalda / Dorsales:** Jalón al pecho, Dominadas, Remo con barra, Remo unilateral con mancuerna.
3. **Hombros:** Press militar con barra, Elevaciones laterales, Face pull en polea, Press sentado con mancuernas.
4. **Bíceps:** Curl con barra, Curl martillo, Curl en banco Scott, Dominadas supinas.
5. **Tríceps:** Press francés barra Z, Extensiones polea alta cuerda, Fondos en paralelas, Patada de tríceps.
6. **Cuádriceps:** Sentadilla trasera con barra, Prensa inclinada, Extensiones en máquina, Zancadas con mancuernas.
7. **Isquiotibiales:** Peso muerto rumano, Curl femoral acostado en máquina, Buenos días con barra.
8. **Glúteos:** Hip Thrust con barra olímpica, Puente de glúteo, Patada trasera en polea.
9. **Abdomen:** Plancha isométrica, Rueda abdominal, Elevaciones de piernas colgado, Crunch en polea.

### 4.2. Capacidades Multimedia de Cada Ejercicio:
* **Perspectivas:** Alternancia con un clic entre **Vista Frontal** y **Vista Lateral**.
* **Demostradores:** Alternancia entre **Hombre (👨)** y **Mujer (👩)**.
* **Formato de Video:** Streams directos en MP4 HD optimizados en bucle continuo (`autoplay loop muted playsinline`).
* **Instrucciones:** Pasos técnicos numerados en español con postura, respiración y tips biomecánicos.

---

## 5. 🔌 Contratos de la API REST (`app.py`)

* `GET /`: Carga la interfaz SPA (`templates/index.html`).
* `GET /api/exercises`: Retorna los ejercicios en formato JSON. Soporta filtrado por parámetro query `?muscle=Pecho`.
* `GET /api/data`: Carga en paralelo multihilo todos los atletas, staff, asistencias y evaluaciones desde Airtable.
* `POST /api/login/staff`: Autenticación con doble factor (Usuario + PIN) o PIN Maestro (`MASTER_PIN = "Fg050522"`).
* `POST /api/save`: Inserción o actualización genérica en Airtable.
* `POST /api/attendance/save`: Guardado masivo por lotes de asistencias por fecha y categoría.
* `POST /api/generate_ai_session`: Generación de sesiones de cancha mediante Gemini AI.
* `POST /api/ai/fisica`: Generación de planillas de acondicionamiento físico.
* `DELETE /api/delete/<table_name>/<record_id>`: Eliminación segura de registros.

---

## 6. 📱 Rutina de Gym y Exportación
* **Estado en Frontend:** `window.app.gymWorkout = []`.
* **Parámetros por Ejercicio:** Series (Sets), Repeticiones (Reps), Carga (kg), Pausa de Descanso (seg).
* **Exportación PDF:** Genera una ficha técnica con estilos corporativos PipeGil (`#1e1b4b` y `#10b981`), datos del alumno, tabla de dosificación y enlaces web clicables a los videos de técnica.
* **Compartir WhatsApp:** Genera el enlace `https://api.whatsapp.com/send?text=...` formateado con emojis, parámetros de carga y enlaces a los videos para el alumno.

---

## 7. 🚀 Guía Rápida para Retomar Trabajo (Cero Fricción)

### Para continuar el desarrollo en este equipo:
1. Navega a `C:\Users\Usuario\Desktop\pipegilentrenamiento`.
2. Para probar localmente: ejecuta [INICIAR_LOCAL.bat](file:///C:/Users/Usuario/Desktop/pipegilentrenamiento/INICIAR_LOCAL.bat) y abre `http://localhost:5000`.
3. Para consultar o editar código:
   - Frontend: [templates/index.html](file:///C:/Users/Usuario/Desktop/pipegilentrenamiento/templates/index.html)
   - Backend / Endpoints: [app.py](file:///C:/Users/Usuario/Desktop/pipegilentrenamiento/app.py)
   - Catálogo de Ejercicios: [static/data/exercises_db.json](file:///C:/Users/Usuario/Desktop/pipegilentrenamiento/static/data/exercises_db.json)
4. Para desplegar cambios en la nube:
   ```bash
   git add .
   git commit -m "Descripción del cambio"
   git push origin main
   ```
   *Render detecta automáticamente el push y despliega la nueva versión en 60-90 segundos.*
