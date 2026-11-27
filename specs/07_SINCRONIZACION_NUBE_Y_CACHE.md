# 🔄 ESPECIFICACIÓN 07: SINCRONIZACIÓN EN LA NUBE Y CACHÉ
## PipeGil Entrenamiento Platform

---

## 1. Estrategia de Carga y Sincronización
- **Arranque en Frío:** Al abrir la plataforma, la SPA dispara `window.app.syncFromCloud()` hacia `/api/data`.
- **Estrategia Paralela:** El servidor Flask consulta simultáneamente las tablas de Airtable mediante hilos para optimizar tiempos de latencia.
- **Manejo de Errores Silencioso:** Si Airtable excede el límite de cuota (Rate Limit 5 req/seg), el sistema reintenta con backoff exponencial.

---

## 2. Resiliencia en el Cliente
- **Persistencia en `sessionStorage`:** Las credenciales de sesión activa (`role`, `coach_data`) se mantienen mientras la pestaña permanezca abierta.
- **Categorías Personalizadas en `localStorage`:** Los renombramientos y creaciones de categorías dinámicas persisten en el navegador del administrador sin requerir migraciones complejas en la base de datos.
- **Protección de Enlaces Vacíos (`safe_link`):** En `app.py`, se asegura que campos relacionados vacíos retornen listas vacías en vez de arrojar `KeyError` o valores nulos que rompan los gráficos de radar.
