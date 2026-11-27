# 📓 BITÁCORA DE DESARROLLO Y CAMBIOS
## Proyecto: PipeGil Entrenamiento

---

## 📅 Registro de Cambios

### [2026-11-27] - Transición a PipeGil Entrenamiento y Estructuración de Workspace
- **Renombramiento del Proyecto:**
  - Se actualizó el título y encabezados de la plataforma a **PipeGil Entrenamiento**.
  - Se ajustó el archivo de infraestructura de Render (`render.yaml`) con el nuevo nombre de servicio: `name: pipegilentrenamiento`.
  - Se actualizaron los títulos, logos y modales de inicio de sesión en `templates/index.html`.
- **Creación del Workspace Centralizado:**
  - Se creó la carpeta de trabajo dedicada en el Escritorio: `C:\Users\Usuario\Desktop\pipegilentrenamiento`.
  - Se generó el paquete completo de especificaciones técnicas en `specs/` (01 a 08 y README).
  - Se estructuró el `MEMORY_BANK.md`, `ESTADO_ACTUAL_Y_REGLAS.md`, `AGENTS.md` y `BITACORA.md`.
  - Se integró el script de inicio local directo `INICIAR_LOCAL.bat`.

---

### [2026-03-25] - Versión Staging con Mejoras de Sincronización y Staff
- Implementación de `safe_link` en `app.py` para registros vacíos de Airtable.
- Visualización y edición de PINs de staff desde el panel de administración.
- Login de staff con verificación de Nombre de Usuario + PIN.
- Creación de Blueprint `render.yaml` y sincronización con GitHub `potros-pruebas-`.
