# 📓 BITÁCORA DE DESARROLLO Y REGISTRO DE VERSIONES
# Proyecto: PipeGil Entrenamiento

---

## 📅 Historial Detallado de Hitos y Cambios

### [2026-11-27] - Fase 3: Integración de Videos MuscleWiki y Módulo Gym Completo
* **Extracción de Contenido Biomecánico:**
  - Desarrollo de scraper inteligente (`scratch/build_exercise_db.py`) para extraer 36 ejercicios clave en español desde MuscleWiki (`musclewiki.com/es-es/exercises/*`).
  - Extracción de videos en formato MP4 de alta velocidad con perspectivas frontal y lateral para ambos géneros (Hombre y Mujer).
  - Almacenamiento local persistido en `static/data/exercises_db.json`.
* **Desarrollo Backend (`app.py`):**
  - Implementación del endpoint `@app.route('/api/exercises')` con soporte para filtrado dinámico por grupo muscular.
  - Corrección de compatibilidad en arranque local (puerto estándar 5000).
* **Desarrollo Frontend (`templates/index.html`):**
  - Incorporación del botón de acceso directo `🏋️ GYM & VIDEOS` en la barra de navegación superior.
  - Creación de la vista completa `<section id="view-gym" class="view">`:
    - Banner corporativo con logo oficial de PipeGil y descripción de alto impacto.
    - Barra de búsqueda interactiva en tiempo real por nombre de ejercicio o equipo.
    - Selector tipo chips de grupos musculares (Todos, Pecho, Espalda, Hombros, Bíceps, Tríceps, Cuádriceps, Isquios, Glúteos, Abdomen).
    - Tarjetas de ejercicio con reproductor de video HTML5 en loop, conmutadores interactivos Hombre/Mujer y Frente/Lateral, badges de dificultad/equipo y pasos técnicos desplegables.
  - Creación del modal interactivo `gymWorkoutModal` ("Mi Rutina de Gym"):
    - Carrito de rutina con contador en tiempo real.
    - Edición en vivo de Series, Reps, Peso (kg) y Pausa de Descanso (seg).
    - Botón para exportar rutina a PDF corporativo con enlaces web a los videos.
    - Botón para compartir por WhatsApp con mensaje pre-estructurado.
* **Integración del Logo Oficial:**
  - El logo subido por el usuario (`WhatsApp Image 2026-11-27 at 8.13.51 AM.jpeg`) fue vinculado como `static/logos/logo-pipegil.jpg` en la barra superior, bienvenida, modales y exportaciones PDF.
* **Control de Versiones y Despliegue:**
  - Commits `829f04e` y `7fd83ae` confirmados y enviados a la rama `main` del repositorio remoto GitHub (`luisfelipegillopez-svg/potros-pruebas-`).
  - Despliegue continuo ejecutado y validado en Render.com.

---

### [2026-11-27] - Fase 2: Renombramiento y Creación del Workspace Centralizado
* **Renombramiento Corporativo:**
  - Transición del nombre de la plataforma de `potros-pruebas` a **PipeGil Entrenamiento**.
  - Actualización de títulos en HTML, metadata, y Blueprint de despliegue `render.yaml` (`name: pipegilentrenamiento`).
* **Creación del Workspace Dedicado:**
  - Creación del directorio de trabajo en el Escritorio: `C:\Users\Usuario\Desktop\pipegilentrenamiento`.
  - Configuración del paquete de especificaciones técnicas en `specs/` (01 a 08 y README).
  - Creación de los archivos de gobernanza: `MEMORY_BANK.md`, `ESTADO_ACTUAL_Y_REGLAS.md`, `AGENTS.md` y script de un solo clic `INICIAR_LOCAL.bat`.

---

### [2026-03-25] - Fase 1: Arquitectura Staging y Mejoras en Staff
* **Sincronización Segura:** Implementación de `safe_link` en `app.py` para evitar que campos nulos de Airtable rompan los gráficos radar de Chart.js.
* **Autenticación Staff:** Doble factor con Nombre de Usuario y PIN de acceso para entrenadores.
* **Concurrencia:** Inyección de consultas multihilo paralelas para optimizar tiempos de carga desde Airtable Cloud.
