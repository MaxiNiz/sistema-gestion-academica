<div align="center">

# Sistema de Gestión Académica

**Plataforma web que reemplazó las planillas de Excel de un instituto de educación superior:**<br>
**alumnos, cuotas y pagos, notas, asistencias, mesas de examen y legajos en un solo lugar.**

![Estado](https://img.shields.io/badge/estado-en%20producci%C3%B3n-1f8a4c?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap%205-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<img src="docs/img/hero.jpg" alt="Panel de Pagos del sistema en escritorio y en celular" width="100%">

Diseñado, desarrollado, desplegado y mantenido por **[Maximiliano Niz](https://www.linkedin.com/in/maximiliano-niz-cyber)** · En producción desde 2026

<sub>El código es privado (es el sistema de un cliente). Este repositorio documenta el proyecto. Las capturas usan datos de ejemplo y la marca del cliente fue reemplazada.</sub>

</div>

---

## En pocas palabras

| | |
|---|---|
| 🏫 **Cliente** | Instituto de educación superior privado de Argentina, con varias sedes y carreras. |
| 🧩 **Problema** | Alumnos, cuotas, notas y asistencias en planillas separadas por sede y carrera, con datos duplicados y cruces manuales para cobrar o armar mesas de examen. |
| ✅ **Resultado** | Un sistema web con **16 módulos**, **5 roles** con permisos por acción, **portal del alumno**, **correos automáticos** y **copias de seguridad diarias cifradas**. |
| 👤 **Mi rol** | De punta a punta y en solitario: relevamiento con la institución, diseño de la base, backend, frontend, migración de datos, seguridad, despliegue, manual de usuario y soporte. |

---

## Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/img/inicio.jpg" alt="Pantalla de inicio"><br><sub><b>Inicio.</b> Accesos directos según el rol del usuario; menú agrupado por área.</sub></td>
    <td width="50%"><img src="docs/img/pagos.jpg" alt="Panel de pagos"><br><sub><b>Panel de Pagos.</b> Recaudado y adeudado en vivo, filtros por carrera, sede, estado y período.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/legajos.jpg" alt="Gestión de legajos"><br><sub><b>Legajos.</b> Documentación digital de cada alumno; el legajo completo habilita a rendir finales.</sub></td>
    <td><img src="docs/img/mesas.jpg" alt="Mesas de examen"><br><sub><b>Mesas de examen.</b> Ciclo abierta → cerrada → finalizada, con inscripción validada.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/aranceles.jpg" alt="Gestión de aranceles"><br><sub><b>Aranceles.</b> Generación masiva de cuotas por carrera y sede, o ajuste individual por alumno.</sub></td>
    <td><img src="docs/img/logs.jpg" alt="Panel de auditoría"><br><sub><b>Auditoría.</b> Quién hizo cada cambio, cuándo y desde qué IP, con filtros.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/login.jpg" alt="Ingreso al sistema"><br><sub><b>Ingreso.</b> Verificación anti-bots de Cloudflare y cambio de contraseña obligatorio al primer ingreso.</sub></td>
    <td><img src="docs/img/usuarios.jpg" alt="Administración de usuarios"><br><sub><b>Usuarios.</b> Alta de personal, roles y permisos por módulo y acción.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/img/movil.jpg" alt="El sistema en el celular" width="85%"><br><sub><b>Responsive.</b> El mismo sistema en el celular, con el menú desplegable.</sub></p>

---

## Qué hace

| Módulo | Detalle |
|---|---|
| **Alumnos y legajos** | Inscripción, datos personales y familiares, legajo digital con documentación. Bajas con motivo, reversibles. |
| **Carreras y materias** | Varias sedes y carreras, plan de estudios, horarios y correlatividades. |
| **Cuotas y pagos** | Aranceles por carrera y sede, cobro con comprobante, deudores, reporte de caja imprimible e histórico de recaudación. |
| **Portal del alumno** | El alumno ingresa con su DNI y un código por correo, consulta su cuenta y avisa pagos con comprobante; tesorería los aprueba. |
| **Académico** | Asistencias (regla del 75%), notas, regularidades con vencimiento, homologaciones por disposición, inscripción a materias y a mesas de examen. |
| **Egresados** | Pase automático al aprobar la última materia, padrón de egresados y analítico. |
| **Usuarios y auditoría** | Roles (superadmin, rector, bedel, administrativo, tesorero) con permisos por módulo y acción; registro de actividad legible. |
| **Notificaciones** | Correos de pago registrado, factura, mesa publicada, inscripción a final, nota de final y regularidad por vencer. |

### Reglas de negocio llevadas al código

Las reglas que la institución aplicaba "de memoria" se relevaron y quedaron como validaciones del servidor:

- Se aprueba con **6**. Un final desaprobado cuenta como **intento** (máximo 7) y el alumno sigue regular.
- La regularidad vence a los **2 años**; el sistema avisa antes por correo y la bedelía la resuelve (cargar final, prorrogar o dejar libre).
- Para rendir recuperatorios y finales se exige **75% de asistencia**, calculado sobre las clases de la sede y el año del alumno.
- "Cuotas al día" cuenta solo las cuotas vencidas **hasta el mes en curso**.
- Para inscribirse a un final se validan **correlativas, legajo completo y deuda** antes de aceptar la inscripción.

---

## Arquitectura

```mermaid
flowchart LR
    U["Personal<br>(navegador o celular)"] --> CF
    A["Alumnos<br>(portal)"] --> CF
    CF["Cloudflare<br>DNS · WAF · límite de intentos · Turnstile"] --> R
    subgraph R["Render"]
        API["FastAPI<br>+ Jinja2 / HTMX"]
    end
    API --> DB[("Supabase<br>PostgreSQL + funciones RPC")]
    API --> ST[("Supabase Storage<br>legajos y comprobantes")]
    API --> M["Resend<br>correos transaccionales"]
    GH["GitHub Actions<br>copia diaria cifrada"] -.-> DB
    GH -.-> ST
```

**Decisiones técnicas**

- **Renderizado en el servidor con HTMX.** Pantallas rápidas y una sola base de código en Python, sin un frontend separado que mantener.
- **Lógica pesada en PostgreSQL.** Estadísticas, búsquedas paginadas y reglas académicas viven en funciones RPC: menos viajes entre la aplicación y la base, y los mismos números en todas las pantallas.
- **Staging igual a producción.** Cada cambio de base se aplica primero en staging y después en producción; los correos están bloqueados en staging para no escribirle a alumnos reales.
- **Despliegue por ramas.** Cada versión se prueba desplegada antes de pasar a producción; volver atrás es cambiar de rama.

---

## Seguridad

Vengo de ciberseguridad (ISC2 CC), así que la seguridad fue parte del diseño desde el principio:

- **Autenticación.** Contraseñas con bcrypt, sesión firmada, **una sesión activa por usuario**, cierre por inactividad y cambio de contraseña obligatorio al primer ingreso.
- **Autorización.** Permisos por rol, módulo y acción, verificados en el servidor en cada pedido.
- **Borde.** Cloudflare con verificación anti-bots (Turnstile) en el ingreso y el portal y límite de intentos contra fuerza bruta.
- **Encabezados.** HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` y `Cache-Control: no-store` en las páginas con datos.
- **Trazabilidad.** Registro de cada acción con usuario e IP real del cliente (detrás del proxy).
- **Continuidad.** Copia diaria de la base y semanal de los archivos, cifrada con AES-256 y con procedimiento de restauración documentado.

---

## Migración de datos

Uno de los trabajos centrales fue **migrar años de planillas Excel desorganizadas** (notas y asistencias de varias carreras y sedes) a una base relacional:

1. Carga en una base de **staging** con el mismo esquema que producción, para auditar sin riesgo.
2. Scripts de carga con modo de prueba (**dry run**), reglas de normalización y reportes de inconsistencias por sede y carrera.
3. Revisión de los reportes con la institución y corrección en origen.
4. Copia verificada de staging a producción una vez validados los datos.

---

## Calidad

- **Pruebas automáticas** de los flujos críticos (cobros, mesas, finales, bajas, homologaciones, portal, seguridad) contra una base simulada.
- **Prueba en vivo** con un script que recorre las pantallas del sistema en producción sin modificar datos e informa errores y tiempos de respuesta.
- **Manual de usuario** ilustrado para el personal de la institución.

---

## Stack

| Capa | Tecnologías |
|---|---|
| Backend | Python, FastAPI, Jinja2 |
| Frontend | HTMX, Bootstrap 5, Bootstrap Icons, CSS propio (tema institucional) |
| Datos | Supabase: PostgreSQL, funciones RPC en PL/pgSQL, Storage |
| Infraestructura | Render, Cloudflare (DNS, WAF, Turnstile), GitHub Actions |
| Correo | Resend |

---

<details>
<summary><b>🇬🇧 English summary</b></summary>

<br>

**Academic Management System** — a production web platform that replaced a private higher-education institute's spreadsheets: students, tuition and payments, grades, attendance, exam boards and student records in one place.

- **My role:** sole developer, end to end — requirements gathering with the client, database design, backend and frontend, data migration from years of messy Excel files, security, deployment, user manual and ongoing support.
- **Scope:** 16 modules, 5 roles with per-action permissions, a student self-service portal, transactional emails and encrypted daily backups.
- **Stack:** Python, FastAPI, Jinja2, HTMX, Bootstrap 5, PostgreSQL (Supabase, PL/pgSQL RPC functions), Render, Cloudflare, GitHub Actions, Resend.
- **Security by design** (ISC2 CC background): bcrypt, signed single-session cookies with inactivity timeout, server-side RBAC, Cloudflare WAF + Turnstile + rate limiting, security headers, audit log with real client IP, AES-256 encrypted backups with a documented restore procedure.
- **Engineering practices:** staging mirrors production, branch-based deployments with instant rollback, automated tests on critical flows, and a read-only live smoke test.

The source code is private (client system); this repository documents the project. Screenshots use sample data with the client's branding removed.

</details>

---

<div align="center">

**¿Te interesa el proyecto o querés hablar de trabajo?**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maximiliano%20Niz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maximiliano-niz-cyber)
[![GitHub](https://img.shields.io/badge/GitHub-MaxiNiz-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MaxiNiz)

</div>
