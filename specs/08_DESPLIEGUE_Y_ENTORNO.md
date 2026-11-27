# 🚀 ESPECIFICACIÓN 08: DESPLIEGUE Y CONFIGURACIÓN DE ENTORNO
## PipeGil Entrenamiento Platform

---

## 1. Despliegue en la Nube (Render.com)

El archivo `render.yaml` define el servicio web para Render:
```yaml
services:
  - type: web
    name: pipegilentrenamiento
    runtime: python
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn app:app
    envVars:
      - key: AIRTABLE_TOKEN
        sync: false
      - key: AIRTABLE_BASE_ID
        sync: false
      - key: GEMINI_API_KEY
        sync: false
      - key: MASTER_PIN
        default: Fg050522
      - key: PORT
        value: 5000
```

### Pasos para Activar en Render:
1. En el panel de Render, conectar el repositorio de GitHub con el proyecto.
2. Definir las variables de entorno:
   - `AIRTABLE_TOKEN`: Token personal de Airtable.
   - `AIRTABLE_BASE_ID`: `appczH8CG08DHek22`.
   - `GEMINI_API_KEY`: API Key de Google Gemini.
   - `MASTER_PIN`: PIN maestro de acceso (por defecto `Fg050522`).

---

## 2. Ejecución Local (Windows)
Para correr el proyecto en la red local y probar desde tablets o celulares:
```bash
python app.py
```
O ejecutando el archivo directo de inicio rápido: `INICIAR_LOCAL.bat`.
El servidor queda escuchando en `http://localhost:5000` y en la IP local (ej. `http://192.168.1.X:5000`).
