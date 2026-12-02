# Sistema de Gestión Académica para un instituto de educación superior

**Sistema de gestión para un instituto de educación superior privado de Argentina: alumnos, carreras, cuotas y pagos, notas, asistencias, mesas de examen y legajos, en una sola plataforma web.**

En producción desde 2026 · Desarrollado por [Maximiliano Niz](https://www.linkedin.com/in/maximiliano-niz-cyber) · Código privado (sistema de un cliente); este repositorio documenta el proyecto.

---

## El problema

La institución llevaba alumnos, cuotas, notas y asistencias en planillas de Excel separadas por sede y carrera, con datos duplicados e inconsistentes. Cobrar, saber quién estaba al día, armar las mesas de examen o verificar correlatividades requería cruzar planillas a mano.

## Qué hace

| Módulo | Detalle |
|---|---|
| **Alumnos y legajos** | Inscripción, datos personales y familiares, legajo digital con documentación; el legajo completo se exige para rendir finales. |
| **Carreras y materias** | Varias sedes y carreras, plan de estudios, horarios y correlatividades. |
| **Cuotas y pagos** | Aranceles por carrera, registro de pagos, comprobantes subidos por el alumno y aprobados por tesorería, morosos y reporte de recaudación imprimible. |
| **Académico** | Asistencias, calificaciones, regularidades, inscripción a materias y a mesas de examen con validación de correlatividades, intentos y vencimiento de regularidad. |
| **Egresados e histórico** | Padrón por carrera, egresados e historial académico de cada alumno. |
| **Usuarios y auditoría** | Roles (superadmin, rector, bedel, administrativo, tesorero) con permisos por módulo y acción, y registro de actividad. |
| **Notificaciones** | Correos transaccionales a alumnos y personal. |

## Migración de datos

Uno de los trabajos centrales fue **migrar años de planillas Excel desorganizadas** (notas y asistencias de varias carreras y sedes) a una base relacional:

- Carga primero en una base de *staging* con el mismo esquema que producción, para auditar sin riesgo.
- Scripts de carga con modo de prueba (*dry run*), reglas de normalización y reportes de inconsistencias por sede y carrera.
- Copia verificada de staging a producción una vez validados los datos.

## Seguridad y operación

- Contraseñas con bcrypt, sesión firmada, cambio de contraseña obligatorio en el primer ingreso.
- Permisos por rol, módulo y acción verificados en el servidor.
- Registro de actividad de los usuarios.
- Copia de seguridad diaria de la base y semanal de los archivos, cifrada (AES-256) y con procedimiento de restauración documentado.
- Entornos separados de staging y producción; despliegue desde ramas probadas.

## Stack

**Backend:** Python, FastAPI, Supabase (PostgreSQL, funciones RPC, Storage) · **Frontend:** Jinja2, Bootstrap 5, HTMX · **Infraestructura:** Render, Cloudflare (DNS), GitHub Actions (respaldos) · **Correo:** Resend / SendGrid.

## Forma de trabajo

- Desarrollo por ramas probadas en un entorno desplegado antes de pasar a producción.
- Cambios de base de datos aplicados en staging y producción en paralelo.
- Relevamiento de reglas académicas con la institución (aprobación con 6, 7 intentos o 2 años de regularidad, cuotas al día hasta el mes en curso) traducido a validaciones del sistema.
