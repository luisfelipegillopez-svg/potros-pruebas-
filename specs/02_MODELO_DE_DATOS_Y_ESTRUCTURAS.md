# 📊 ESPECIFICACIÓN 02: MODELO DE DATOS Y ESTRUCTURAS
## PipeGil Entrenamiento Platform

---

## 1. Esquema de Entidades en Airtable

### 1.1. Tabla: `Jugadoras`
Contiene la base de atletas registradas en el sistema.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Nombre` | String (Single Line) | Nombre completo del deportista. |
| `Categoría` | Single Select / String | Categoría (Benjamín, Mini 1 y 2, Infantil A1, Juvenil, etc.). |
| `DNI` | Number / String | Documento de identidad (usado para consulta de acudientes). |
| `Año` | Number | Año de nacimiento. |
| `Estatura` | Number (Float) | Altura en metros o centímetros. |
| `Envergadura` | Number (Float) | Alcance horizontal de brazos. |
| `Peso` | Number (Float) | Peso corporal en kilogramos. |
| `SJ` | Number (Float) | Squat Jump (cm). |
| `CMJ` | Number (Float) | Countermovement Jump (cm). |
| `Salto Libre` | Number (Float) | Salto libre con carrera (cm). |
| `Alcance Remate` | Number (Float) | Alcance de ataque (m). |
| `Alcance Bloqueo` | Number (Float) | Alcance en bloqueo estático/desplazamiento (m). |
| `Notas` | Long Text | Datos de salud en formato delimitado (`RH:`, `EPS:`, `EMERGENCIA:`, `ALERGIAS:` e historial JSON). |

---

### 1.2. Tabla: `Staff`
Entrenadores y administradores del club.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Nombre` | String | Nombre del entrenador o directivo. |
| `Rol` | Single Select | `superadmin`, `subadmin`, `coach`. |
| `PIN` | String | Código numérico o alfanumérico de acceso. |
| `Usuario` | String | Nombre de usuario único para inicio de sesión seguro. |
| `Equipos` | Multiple Select / String | Categorías asignadas que puede gestionar y entrenar. |

---

### 1.3. Tabla: `Asistencia`
Control de presentismo por sesión y equipo.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Fecha` | Date (YYYY-MM-DD) | Día de la sesión de entrenamiento. |
| `Jugadora` | Link to `Jugadoras` | Relación con el registro de la deportista. |
| `Asistió` | Checkbox / Boolean | Booleano que indica presencia (`true`/`false`). |
| `Equipo` | String | Categoría de la sesión de asistencia. |
