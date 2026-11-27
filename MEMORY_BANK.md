# 🧠 BANCO DE MEMORIA (MEMORY BANK)
## Proyecto: PipeGil Entrenamiento

---

## 📌 Contexto Activo del Proyecto
- **Nombre actual:** `pipegilentrenamiento` (antes `potros-pruebas` / `Potros Sports`).
- **Ubicación local principal:** `C:\Users\Usuario\Desktop\pipegilentrenamiento`.
- **Despliegue Cloud:** [Render.com](https://render.com) bajo el servicio web `pipegilentrenamiento` (URL activa de staging: `https://potros-pruebas.onrender.com`).
- **Repositorio Git remoto:** `https://github.com/luisfelipegillopez-svg/potros-pruebas-.git`.

---

## 🏛️ Decisiones de Arquitectura Consolidadas
1. **Frontend Desacoplado pero Unificado:** Todo el frontend vive en `templates/index.html` servido por Flask, evitando la complejidad de bundles externos y permitiendo edición ágil en vivo.
2. **Seguridad Staff de Doble Factor:** Se requiere Usuario + PIN para ingresar al rol técnico, protegiendo las plantillas de entrenamiento y datos biomédicos de los atletas.
3. **Resiliencia de Radar Biométrico:** Las relaciones en blanco de Airtable se filtran con `safe_link` para que los cálculos de Chart.js nunca fallen.
4. **Protección de Funcionalidad Operativa:** Ningún cambio de diseño o lógica puede degradar las herramientas de generación de planes de IA (Cancha y Físico) ni la estructura de asistencias.

---

## 🛠️ Tecnologías y Dependencias
- **Backend:** Python 3.x, Flask, Gunicorn, `requests`, `google-generativeai`, `python-dotenv`.
- **Base de Datos:** Airtable REST API (`appczH8CG08DHek22`).
- **Frontend:** TailwindCSS, Chart.js, HTML2PDF bundle.
- **Hosting:** Render.com (Plan Free / Starter con Blueprint YAML).
