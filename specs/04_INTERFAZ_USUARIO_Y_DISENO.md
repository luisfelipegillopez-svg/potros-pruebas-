# 🎨 ESPECIFICACIÓN 04: INTERFAZ DE USUARIO Y EXPERIENCIA (UI/UX)
## PipeGil Entrenamiento Platform

---

## 1. Identidad Visual y Diseño
- **Estilo:** Dark Indigo & Vibrant Emerald.
- **Tipografía:** *Inter* (Google Fonts) en cortes `300`, `400`, `600`, `800`, `900`.
- **Sensación:** Sofisticada, moderna, ágil y de alto impacto deportivo.

### Paleta Cromática
- Primario Profundo: `#1e1b4b` (Tailwind `indigo-950`).
- Acento de Energía: `#10b981` (Tailwind `emerald-500`) y `#34d399` (`emerald-400`).
- Fondos Claros: `#f8fafc` (Tailwind `slate-50`).
- Tarjetas y Contenedores: `#ffffff` con bordes sutiles y radios amplios (`rounded-[35px]` / `rounded-[50px]`).

---

## 2. Vistas Principales (SPA Routing)

1. **`view-categories`**: Vista pública inicial con banner corporativo, radar global y acceso a las tarjetas de categorías (Benjamín, Infantil, Juvenil, etc.).
2. **`view-list`**: Cuadrícula de deportistas con tarjetas individuales, fotos, edades y estatus.
3. **`view-profile`**: Ficha técnica del atleta con radar individual, historial antropométrico y gráfico de salto.
4. **`view-compare`**: Comparador superpuesto de dos atletas en simultáneo con visualización dual en Chart.js.
5. **`view-planning-list`**: Gestor de carpetas por categoría de los microciclos de cancha.
6. **`view-planning-form`**: Formulario interactivo con botón de generación con IA de microciclos y exportación a PDF.
7. **`view-physical-list` & `view-physical-form`**: Laboratorio y formulador de preparación física inteligente.
8. **`view-admin`**: Panel exclusivo para SuperAdmin (edición de roles, gestión de usuarios, PINs y categorías).
