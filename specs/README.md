# 📋 Especificaciones Técnicas del Sistema - PipeGil Entrenamiento

Bienvenido a la documentación técnica central de **PipeGil Entrenamiento** (anteriormente conocido como versión de pruebas / staging).

---

## 📑 Índice de Especificaciones (Specs)

| Archivo | Contenido |
| :--- | :--- |
| [01_ARQUITECTURA_Y_FLUJO_DATOS.md](01_ARQUITECTURA_Y_FLUJO_DATOS.md) | Topología general, arquitectura cliente-servidor (Flask + SPA Vanilla) y ciclo de datos. |
| [02_MODELO_DE_DATOS_Y_ESTRUCTURAS.md](02_MODELO_DE_DATOS_Y_ESTRUCTURAS.md) | Esquema de entidades en Airtable (Jugadoras, Staff, Asistencias, Evaluaciones, Sesiones). |
| [03_CONTRATOS_API_REST.md](03_CONTRATOS_API_REST.md) | Endpoints de la API Flask (`/api/data`, `/api/save`, `/api/generate_ai_session`, etc.). |
| [04_INTERFAZ_USUARIO_Y_DISENO.md](04_INTERFAZ_USUARIO_Y_DISENO.md) | Componentes UI, TailwindCSS, Chart.js (gráficos radar), exportación a PDF. |
| [05_MOTOR_IA_VOLEIBOL.md](05_MOTOR_IA_VOLEIBOL.md) | Integración con Google Gemini (procedimientos, prompts de microciclos y sesiones físicas). |
| [06_SEGURIDAD_ROLES_Y_ACCESO.md](06_SEGURIDAD_ROLES_Y_ACCESO.md) | Sistema de roles (SuperAdmin, SubAdmin, Coach, Parents), PINs y modo de autenticación. |
| [07_SINCRONIZACION_NUBE_Y_CACHE.md](07_SINCRONIZACION_NUBE_Y_CACHE.md) | Resiliencia offline, persistencia local y sincronización con Airtable. |
| [08_DESPLIEGUE_Y_ENTORNO.md](08_DESPLIEGUE_Y_ENTORNO.md) | Despliegue en Render (`render.yaml`), variables de entorno y ejecución local. |

---

## 📌 Documentos de Gobernanza y Memoria
- [MEMORY_BANK.md](../MEMORY_BANK.md): Memoria de contexto persistente, decisiones y restricciones inviolables.
- [BITACORA.md](../BITACORA.md): Historial cronológico de cambios, mejoras y despliegues.
- [ESTADO_ACTUAL_Y_REGLAS.md](../ESTADO_ACTUAL_Y_REGLAS.md): Reglas de oro del código para no romper funcionalidades operativas.
