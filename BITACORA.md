# 📓 BITÁCORA DE DESARROLLO Y CAMBIOS
## Proyecto: PipeGil Entrenamiento

---

## 📅 Registro de Cambios

### [2026-11-27] - Transición a PipeGil Entrenamiento y Módulo Gym con Videos MuscleWiki
- **Integración de Logo Oficial:** Se integró el logo oficial del usuario (`static/logos/logo-pipegil.jpg`) en cabeceras, modales y PDF.
- **Creación de la Zona Gym & Videos HD:**
  - Extracción y normalización de 36 ejercicios biomecánicos con videos demostrativos en MP4 de alta velocidad (perspectivas frontal/lateral y demostradores masculino/femenino) desde MuscleWiki para los 9 grupos musculares principales (Pecho, Espalda, Hombros, Bíceps, Tríceps, Cuádriceps, Isquios, Glúteos y Abdomen).
  - Base de datos local persistida en `static/data/exercises_db.json`.
  - Endpoint REST `/api/exercises` con soporte de filtrado por grupo muscular.
  - Interfaz SPA responsiva con chips de filtrado por músculo, buscador en vivo y tarjeta con reproductor de video HTML5 interactivo.
  - Drawer / Modal interactivo de **"Mi Rutina de Gym"** con configuración de Series, Reps, Peso y Descanso.
  - Exportación de rutina a **PDF profesional** con enlaces directos a los videos y función para **compartir directamente por WhatsApp**.

---

### [2026-03-25] - Versión Staging con Mejoras de Sincronización y Staff
- Implementación de `safe_link` en `app.py` para registros vacíos de Airtable.
- Visualización y edición de PINs de staff desde el panel de administración.
- Login de staff con verificación de Nombre de Usuario + PIN.
- Creación de Blueprint `render.yaml` y sincronización con GitHub `potros-pruebas-`.
