# 🧠 ESPECIFICACIÓN 05: MOTOR DE INTELIGENCIA ARTIFICIAL PARA VOLEIBOL
## PipeGil Entrenamiento Platform

---

## 1. Integración con Google Gemini
- **Librería:** `google-generativeai`.
- **Credencial:** Variable de entorno `GEMINI_API_KEY`.
- **Estrategia de Modelos:** Reintentos en cascada priorizando modelos rápidos y vigentes (`gemini-2.5-flash`, `gemini-1.5-flash`, etc.).
- **Filtros de Seguridad:** Reducción de umbrales a `BLOCK_NONE` en el backend para evitar falsos positivos con términos deportivos (bloqueo, remate, ataque, impacto).

---

## 2. Tipos de Generaciones Inteligentes

### 2.1. Generación de Microciclos de Cancha
- **Entrada:** Categoría, días de entreno, tiempo disponible, número de jugadoras, metodologías pedagógicas y objetivo técnico/táctico.
- **Salida requerida:** Tablas estructuradas en HTML puro con fases (Calentamiento / Fase Central / Vuelta a la Calma), gráficos esquemáticos de cancha con CSS y dosificación de tiempos y repeticiones.

### 2.2. Generación de Preparación Física
- **Entrada:** Categoría, material disponible en gimnasio/cancha, días semanales, duración y foco fisiológico (ej. potencia de tren inferior, pliometría, prevención de lesiones).
- **Salida requerida:** Tabla de ejercicios con series, repeticiones, descansos y descripción biomecánica del gesto técnico del voleibol.
