# 🔐 ESPECIFICACIÓN 06: SEGURIDAD, ROLES Y CONTROL DE ACCESO
## PipeGil Entrenamiento Platform

---

## 1. Modos de Autenticación

La plataforma cuenta con una ventana modal de autenticación accesible mediante el botón **🔒 Acceso**:

### 1.1. Modo Staff Técnico
- Requiere dos factores de conocimiento: **Nombre de Usuario** y **PIN de Acceso**.
- Valida contra los registros de la tabla `Staff` en Airtable y contra el PIN Maestro de contingencia (`MASTER_PIN`).

### 1.2. Modo Consulta Padres / Deportistas
- Requiere únicamente el **Número de Documento (DNI)** del deportista registrado.
- Otorga vista de solo lectura al perfil biométrico y asistencias del atleta correspondiente.

---

## 2. Jerarquía de Roles y Privilegios

| Rol | Privilegios |
| :--- | :--- |
| **`superadmin`** | Acceso total: CRUD de atletas, gestión de staff, edición de PINs y usuarios, creación y eliminación de categorías, generación de IA y administración de sistema. |
| **`subadmin`** | Registro y edición de atletas, registro de asistencias, visualización y generación de planes de preparación física. |
| **`coach`** | Limitado exclusivamente a los equipos asignados en su perfil de Staff. Registro de asistencias, formulación y guardado de microciclos de cancha para sus categorías. |
| **`parent`** / **Público** | Modo de solo lectura de fichas técnicas y gráficos radar. |
