# REMA Server v2.0.0

**REMA** (Registro de Equipos y Materiales) es un sistema de gestión de préstamo de equipos y herramientas para instituciones educativas. Permite a estudiantes solicitar herramientas, a coordinadores aprobar y gestionar préstamos, y a administradores controlar el inventario completo.

---

## Tabla de Contenidos

- [Tech Stack](#tech-stack)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Modelos de Base de Datos](#modelos-de-base-de-datos)
- [Enumeraciones](#enumeraciones)
- [Sistema de Roles y Permisos](#sistema-de-roles-y-permisos)
- [API Endpoints](#api-endpoints)
  - [Health Check](#health-check)
  - [Auth](#auth)
  - [Tools](#tools)
  - [Requests](#requests)
  - [Loans](#loans)
  - [User](#user)
  - [Admin](#admin)
  - [Reports](#reports)
  - [Notifications](#notifications)
  - [Incidents](#incidents)
- [Flujos de Negocio](#flujos-de-negocio)
- [Middleware](#middleware)
- [Sistema de Notificaciones](#sistema-de-notificaciones)
- [Integración de Correo](#integración-de-correo)
- [Auditoría (Movements)](#auditoría-movements)
- [Seguridad](#seguridad)
- [Variables de Entorno](#variables-de-entorno)
- [Instalación y Ejecución](#instalación-y-ejecución)
  - [Local](#local)
  - [Docker](#docker)
- [Scripts Disponibles](#scripts-disponibles)
- [Datos de Semilla](#datos-de-semilla)
- [Credenciales de Prueba](#credenciales-de-prueba)
- [Licencia](#licencia)

---

## Tech Stack

| Categoría | Tecnología |
|-----------|-----------|
| **Runtime** | Node.js 22 + TypeScript 5.8 |
| **Framework** | Express 4.21 |
| **ORM** | Prisma 6.5 |
| **Base de Datos** | MySQL 8 (compatible con TiDB Cloud) |
| **Autenticación** | JWT (jsonwebtoken 9) + bcryptjs 2.4 |
| **Validación** | Zod 3.24 |
| **Correo Electrónico** | Nodemailer 9 (SMTP Brevo) |
| **Dev Tooling** | tsx 4.19 (hot-reload), Prisma CLI |
| **Despliegue** | Docker (multi-stage), docker-compose |

---

## Estructura del Proyecto

```
BackendExpoMel/
├── prisma/
│   ├── schema.prisma           # Modelos, enums, relaciones
│   ├── seed.ts                 # Datos de prueba completos
│   └── migrations/             # 3 migraciones aplicadas
├── src/
│   ├── index.ts                # Bootstrap de Express
│   ├── config/
│   │   └── env.ts              # Variables de entorno validadas con Zod
│   ├── routes/
│   │   ├── index.ts            # Agregador de rutas
│   │   ├── auth.routes.ts
│   │   ├── tools.routes.ts
│   │   ├── requests.routes.ts
│   │   ├── loans.routes.ts
│   │   ├── user.routes.ts
│   │   ├── admin.routes.ts
│   │   ├── reports.routes.ts
│   │   ├── notifications.routes.ts
│   │   └── incident.routes.ts
│   ├── controllers/            # Handlers de Express (9 archivos)
│   ├── services/               # Lógica de negocio (9 archivos)
│   ├── middleware/
│   │   ├── auth.ts             # Verificación JWT
│   │   ├── roles.ts            # Control de acceso por rol
│   │   ├── validate.ts         # Validación Zod (body y query)
│   │   └── errorHandler.ts     # Manejador global de errores
│   ├── validators/             # Schemas Zod (5 archivos)
│   ├── types/
│   │   ├── index.ts            # Interfaces TypeScript
│   │   └── express.d.ts        # Augmentación de Express Request
│   ├── errors/
│   │   └── AppError.ts         # Clase de error personalizada
│   ├── lib/
│   │   └── prisma.ts           # Singleton de PrismaClient
│   └── utils/
│       ├── jwt.ts              # signToken / verifyToken
│       └── response.ts         # Helpers de respuesta HTTP
├── tests/                      # Directorio preparado para tests
├── Dockerfile                  # Build multi-stage (Node 22 Alpine)
├── docker-compose.yml          # MySQL 8 + App
├── tsconfig.json
├── .env
└── package.json
```

---

## Modelos de Base de Datos

### User

Cuenta de usuario del sistema.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `name` | `String` | Nombre completo |
| `email` | `String` (único) | Correo electrónico |
| `password` | `String` | Hash bcrypt |
| `carnet` | `String?` | Carné estudiantil |
| `phone` | `String?` | Teléfono |
| `photo` | `String?` | URL de foto |
| `career` | `String` | Carrera a la que pertenece |
| `workshop` | `String?` | Taller asignado |
| `role` | `UserRole` | Rol en el sistema (default: `STUDENT`) |
| `createdAt` | `DateTime` | Fecha de registro |
| `updatedAt` | `DateTime` | Última actualización |

**Relaciones:** requests, requestReviews, loans, favorites, notifications, incidents, movements

---

### Career

Carreras académicas ofrecidas por la institución.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `name` | `String` (único) | Nombre de la carrera |
| `color` | `String?` | Color hexadecimal para UI |
| `icon` | `String?` | Icono/emoji representativo |

**Relaciones:** workshopAssignments (a través de WorkshopCareer)

---

### Category

Categorías para clasificar herramientas.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `name` | `String` (único) | Nombre de la categoría |
| `icon` | `String?` | Icono representativo |
| `color` | `String?` | Color hexadecimal |

**Relaciones:** tools

---

### Workshop

Talleres o laboratorios físicos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `name` | `String` (único) | Nombre del taller |
| `description` | `String?` | Descripción |
| `location` | `String?` | Ubicación física |

**Relaciones:** careers (a través de WorkshopCareer)

---

### WorkshopCareer

Tabla pivote para relación muchos-a-muchos entre talleres y carreras.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `workshopId` | `Int` (PK compuesta) | FK a Workshop |
| `careerName` | `String` (PK compuesta) | FK a Career |

---

### Tool

Herramientas o equipos disponibles para préstamo.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `name` | `String` | Nombre de la herramienta |
| `cat` | `String` | Categoría (denormalizado) |
| `code` | `String` (único) | Código de inventario |
| `desc` | `String?` | Descripción detallada |
| `brand` | `String?` | Marca |
| `location` | `String` | Ubicación/almacén |
| `totalQty` | `Int` | Cantidad total en inventario |
| `available` | `Int` | Cantidad disponible actual |
| `status` | `ToolStatus` | Estado actual (default: `AVAILABLE`) |
| `image` | `String?` | URL de imagen |
| `maxDays` | `Int` | Máximo de días de préstamo (default: 7) |
| `specs` | `Json?` | Especificaciones técnicas (clave-valor) |
| `careers` | `Json` | Carreras que pueden acceder (array) |
| `minRole` | `String` | Rol mínimo requerido (default: `STUDENT`) |
| `categoryId` | `Int?` | FK a Category |
| `createdAt` | `DateTime` | Fecha de registro |
| `updatedAt` | `DateTime` | Última actualización |

**Relaciones:** category, requests (RequestItem), loans, favorites, incidents, movements

---

### Request

Solicitudes de préstamo creadas por estudiantes.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `userId` | `Int` | FK a User (solicitante) |
| `status` | `RequestStatus` | Estado (default: `PENDING`) |
| `reqDate` | `DateTime` | Fecha solicitada |
| `notes` | `String?` | Notas del solicitante |
| `createdAt` | `DateTime` | Fecha de creación |
| `updatedAt` | `DateTime` | Última actualización |

**Relaciones:** user, items (RequestItem), review (RequestReview), loan

---

### RequestItem

Herramientas individuales dentro de una solicitud.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `requestId` | `Int` | FK a Request |
| `toolId` | `Int` | FK a Tool |
| `qty` | `Int` | Cantidad solicitada |
| `startDate` | `DateTime` | Fecha de inicio |
| `dueDate` | `DateTime` | Fecha de devolución |

---

### RequestReview

Decisión del coordinador sobre una solicitud.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `requestId` | `Int` (único) | FK a Request |
| `coordinatorId` | `Int` | FK a User (coordinador) |
| `action` | `RequestStatus` | Acción (`APPROVED` o `REJECTED`) |
| `comment` | `String?` | Comentario opcional |
| `reviewedAt` | `DateTime` | Fecha de revisión |

---

### Loan

Préstamos activos, devueltos o vencidos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `requestId` | `Int?` (único) | FK a Request (nullable para préstamos directos) |
| `userId` | `Int` | FK a User |
| `toolId` | `Int` | FK a Tool |
| `qty` | `Int` | Cantidad prestada |
| `loanDate` | `DateTime` | Fecha del préstamo |
| `dueDate` | `DateTime` | Fecha límite de devolución |
| `returnDate` | `DateTime?` | Fecha real de devolución |
| `status` | `LoanStatus` | Estado (default: `ACTIVE`) |
| `createdAt` | `DateTime` | Fecha de creación |
| `updatedAt` | `DateTime` | Última actualización |

**Relaciones:** user, tool, request, movements

---

### Movement

Registro de auditoría para cada movimiento de herramienta.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `loanId` | `Int?` | FK a Loan |
| `userId` | `Int?` | FK a User |
| `toolId` | `Int` | FK a Tool |
| `type` | `String` | Tipo de movimiento (`LOAN`, `RETURN`, `OVERDUE`, `MAINTENANCE`, `RESERVED`) |
| `description` | `String?` | Descripción del movimiento |
| `createdAt` | `DateTime` | Fecha del movimiento |

---

### PasswordReset

Códigos de recuperación de contraseña.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `email` | `String` | Correo del usuario |
| `code` | `String` | Código de 6 dígitos |
| `expiresAt` | `DateTime` | Fecha de expiración (TTL 15 min) |
| `used` | `Boolean` | Si ya fue usado |
| `createdAt` | `DateTime` | Fecha de creación |

---

### Favorite

Favoritos de usuarios (herramientas guardadas).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `userId` | `Int` (PK compuesta) | FK a User |
| `toolId` | `Int` (PK compuesta) | FK a Tool |
| `createdAt` | `DateTime` | Fecha en que se agregó |

---

### Incident

Reportes de incidencias sobre herramientas.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `userId` | `Int` | FK a User (reportante) |
| `toolId` | `Int?` | FK a Tool (opcional) |
| `title` | `String` | Título del reporte |
| `description` | `String` | Descripción detallada |
| `severity` | `String` | Severidad (`low`, `medium`, `high`, `critical`) |
| `status` | `String` | Estado (`open`, `in_progress`, `resolved`, `closed`) |
| `resolvedAt` | `DateTime?` | Fecha de resolución |
| `resolution` | `String?` | Notas de resolución |
| `createdAt` | `DateTime` | Fecha de creación |
| `updatedAt` | `DateTime` | Última actualización |

**Nota:** Mapeada a la tabla `incidents` mediante `@@map("incidents")`.

---

### Notification

Notificaciones dentro de la aplicación.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `Int` (PK, autoincrement) | Identificador único |
| `userId` | `Int` | FK a User (destinatario) |
| `title` | `String` | Título de la notificación |
| `message` | `String` | Mensaje |
| `type` | `NotificationType` | Tipo (`ALERT`, `REMINDER`, `INFO`) |
| `read` | `Boolean` | Si fue leída (default: `false`) |
| `link` | `String?` | Deep link a la sección relevante |
| `createdAt` | `DateTime` | Fecha de creación |

---

## Enumeraciones

### ToolStatus
| Valor | Descripción |
|-------|-------------|
| `AVAILABLE` | Disponible para préstamo |
| `IN_USE` | En uso (todas las unidades prestadas) |
| `MAINTENANCE` | En mantenimiento |
| `RESERVED` | Reservado |

### LoanStatus
| Valor | Descripción |
|-------|-------------|
| `ACTIVE` | Préstamo activo |
| `RETURNED` | Devuelto |
| `OVERDUE` | Vencido (moroso) |

### RequestStatus
| Valor | Descripción |
|-------|-------------|
| `PENDING` | Pendiente de revisión |
| `APPROVED` | Aprobado por el coordinador |
| `REJECTED` | Rechazado por el coordinador |

### UserRole
| Valor | Descripción |
|-------|-------------|
| `STUDENT` | Estudiante — puede solicitar herramientas |
| `TEACHER` | Docente — acceso a herramientas con minRole STUDENT o TEACHER |
| `COORDINATOR` | Coordinador — gestiona solicitudes y préstamos |
| `ADMIN` | Administrador — control total del sistema |

### NotificationType
| Valor | Descripción |
|-------|-------------|
| `ALERT` | Alerta importante |
| `REMINDER` | Recordatorio |
| `INFO` | Informativa |

---

## Sistema de Roles y Permisos

| Recurso | STUDENT | TEACHER | COORDINATOR | ADMIN |
|---------|---------|---------|-------------|-------|
| Ver herramientas | Solo minRole STUDENT | STUDENT + TEACHER | Todas | Todas |
| Solicitar préstamo | ✅ | ✅ | ❌ | ❌ |
| Ver solicitudes propias | ✅ | ✅ | ✅ (todas) | ✅ (todas) |
| Aprobar/rechazar solicitudes | ❌ | ❌ | ✅ | ✅ |
| Crear/editar herramientas | ❌ | ❌ | ✅ | ✅ |
| Gestionar préstamos | ❌ | ❌ | ✅ | ✅ |
| CRUD usuarios | ❌ | ❌ | ❌ | ✅ |
| CRUD carreras/categorías/talleres | ❌ | ❌ | ❌ | ✅ |
| Reportes y estadísticas | ❌ | ❌ | ❌ | ✅ |
| Gestionar incidencias | ❌ | ❌ | ❌ | ✅ |
| Eliminar herramientas | ❌ | ❌ | ❌ | ✅ |
| Favoritos | ✅ | ✅ | ✅ | ✅ |
| Notificaciones | ✅ | ✅ | ✅ | ✅ |

---

## API Endpoints

Todas las rutas están montadas bajo el prefijo `/api`.

### Health Check

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/health` | ❌ | Estado del servidor + timestamp |

---

### Auth

Controlador: `auth.controller.ts` — Servicio: `auth.service.ts`

| Método | Ruta | Auth | Validador | Descripción |
|--------|------|------|-----------|-------------|
| `POST` | `/api/auth/register` | ❌ | `registerSchema` | Crea cuenta de estudiante. Genera JWT, envía código de verificación por email. |
| `POST` | `/api/auth/login` | ❌ | `loginSchema` | Login por email o nombre. Devuelve `{ token, user }` con JWT firmado. |
| `GET` | `/api/auth/me` | ✅ | — | Devuelve perfil del usuario autenticado. |
| `PUT` | `/api/auth/password` | ✅ | `passwordSchema` | Cambia contraseña. Requiere contraseña actual + nueva. |
| `POST` | `/api/auth/forgot-password` | ❌ | `forgotPasswordSchema` | Envía código de 6 dígitos al email. Crea registro en PasswordReset con TTL 15 min. |
| `POST` | `/api/auth/verify-code` | ❌ | `verifyCodeSchema` | Verifica que el código sea válido y no haya expirado. |
| `POST` | `/api/auth/reset-password` | ❌ | `resetPasswordSchema` | Establece nueva contraseña. Operación transaccional: actualiza password + marca código como usado. |

---

### Tools

Controlador: `tools.controller.ts` — Servicio: `tool.service.ts`

| Método | Ruta | Auth | Rol | Validador | Descripción |
|--------|------|------|-----|-----------|-------------|
| `GET` | `/api/tools` | ❌ | — | `toolQuerySchema` | Lista herramientas. Filtros: `cat`, `career`, `search` (nombre/código), `categoryId`, `status`. Filtra por `minRole` según el rol del usuario. |
| `GET` | `/api/tools/:id` | ❌ | — | — | Detalle de herramienta. Incluye los últimos 3 movimientos. |
| `GET` | `/api/tools/:id/movements` | ❌ | — | — | Historial completo de movimientos de la herramienta. |
| `POST` | `/api/tools` | ✅ | COORDINATOR, ADMIN | `createToolSchema` | Crea una nueva herramienta con todos sus campos. |
| `PUT` | `/api/tools/:id` | ✅ | COORDINATOR, ADMIN | `updateToolSchema` | Actualiza datos de la herramienta. |
| `DELETE` | `/api/tools/:id` | ✅ | ADMIN | — | Elimina herramienta. Bloqueado si tiene préstamos activos. |
| `PATCH` | `/api/tools/:id/status` | ✅ | COORDINATOR, ADMIN | `statusSchema` | Cambia el estado de la herramienta. Validación: MAINTENANCE bloqueado si hay préstamos activos. |

---

### Requests

Controlador: `requests.controller.ts` — Servicio: `request.service.ts`

| Método | Ruta | Auth | Rol | Validador | Descripción |
|--------|------|------|-----|-----------|-------------|
| `GET` | `/api/requests` | ✅ | — | — | Lista solicitudes. Filtros: `status`, `userId`. Usuarios ven solo las suyas (excepto COORDINATOR/ADMIN que ven todas). |
| `POST` | `/api/requests` | ✅ | STUDENT | `createRequestSchema` | Crea solicitud con `items[]` (toolId, qty, startDate, dueDate). Validaciones: disponibilidad, acceso por carrera, maxDays. Notifica a coordinadores. |
| `PATCH` | `/api/requests/:id/approve` | ✅ | COORDINATOR, ADMIN | — | Aprueba solicitud. Transacción: crea Loans, decrementa stock, crea Movements, notifica al estudiante. |
| `PATCH` | `/api/requests/:id/reject` | ✅ | COORDINATOR, ADMIN | `rejectSchema` | Rechaza solicitud con comentario opcional. Crea RequestReview + notifica. |

---

### Loans

Controlador: `loans.controller.ts` — Servicio: `loan.service.ts`

| Método | Ruta | Auth | Rol | Validador | Descripción |
|--------|------|------|-----|-----------|-------------|
| `GET` | `/api/loans` | ✅ | COORDINATOR, ADMIN | — | Lista préstamos. Filtros: `status`, `userId`, `overdue` (true/false). |
| `POST` | `/api/loans` | ✅ | COORDINATOR, ADMIN | `createLoanSchema` | Préstamo directo (sin solicitud previa). Crea Loan + Movement, decrementa stock. |
| `PATCH` | `/api/loans/:id/return` | ✅ | COORDINATOR, ADMIN | `returnSchema` | Procesa devolución. Marca RETURNED, registra returnDate, incrementa stock, restaura estado AVAILABLE, notifica. |

---

### User

Controlador: `user.controller.ts`

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/user/loans` | ✅ | Préstamos del usuario autenticado. |
| `GET` | `/api/user/requests` | ✅ | Solicitudes del usuario autenticado. |
| `GET` | `/api/user/favorites` | ✅ | Lista de herramientas favoritas del usuario. |
| `POST` | `/api/user/favorites/:toolId` | ✅ | Agrega herramienta a favoritos (upsert para evitar duplicados). |
| `DELETE` | `/api/user/favorites/:toolId` | ✅ | Elimina herramienta de favoritos. |
| `PUT` | `/api/user/profile` | ✅ | Actualiza nombre, teléfono y carné del perfil. |

---

### Admin

Controlador: `admin.controller.ts` — Todos requieren rol `ADMIN`.

| Método | Ruta | Validador | Descripción |
|--------|------|-----------|-------------|
| `GET` | `/api/admin/stats` | — | Estadísticas del dashboard: total herramientas, disponibles, en uso, mantenimiento, solicitudes pendientes, préstamos activos, total usuarios. |
| `GET` | `/api/admin/users` | — | Lista usuarios. Filtros: `role`, `career`. |
| `POST` | `/api/admin/users` | `createUserSchema` | Crea usuario de cualquier rol. |
| `PUT` | `/api/admin/users/:id` | `updateUserSchema` | Actualiza datos de un usuario. |
| `DELETE` | `/api/admin/users/:id` | — | Elimina usuario. |
| `GET` | `/api/admin/careers` | — | Lista carreras. |
| `POST` | `/api/admin/careers` | `careerSchema` | Crea carrera. |
| `PUT` | `/api/admin/careers/:id` | `careerSchema` | Actualiza carrera. |
| `DELETE` | `/api/admin/careers/:id` | — | Elimina carrera. |
| `GET` | `/api/admin/categories` | — | Lista categorías. |
| `POST` | `/api/admin/categories` | `categorySchema` | Crea categoría. |
| `PUT` | `/api/admin/categories/:id` | `categorySchema` | Actualiza categoría. |
| `DELETE` | `/api/admin/categories/:id` | — | Elimina categoría. |
| `GET` | `/api/admin/workshops` | — | Lista talleres con sus carreras asociadas. |
| `POST` | `/api/admin/workshops` | `workshopSchema` | Crea taller. |
| `PUT` | `/api/admin/workshops/:id` | `workshopSchema` | Actualiza taller. |
| `DELETE` | `/api/admin/workshops/:id` | — | Elimina taller. |

---

### Reports

Controlador: `reports.controller.ts` — Servicio: `stats.service.ts` — Todos requieren `ADMIN`.

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/api/reports/top-tools` | Top 5 herramientas más prestadas (agrupadas por toolId). |
| `GET` | `/api/reports/loans-by-month` | Préstamos agrupados por año-mes. |
| `GET` | `/api/reports/delays` | Tasa de morosidad: porcentaje de préstamos vencidos vs activos. |
| `GET` | `/api/reports/active-users` | Top 5 usuarios con más préstamos realizados. |

---

### Notifications

Controlador: `notifications.controller.ts` — Servicio: `notification.service.ts`

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| `GET` | `/api/notifications` | ✅ | Lista notificaciones del usuario autenticado. Query param: `?unreadOnly=true`. |
| `PATCH` | `/api/notifications/:id/read` | ✅ | Marca notificación como leída. |

---

### Incidents

Controlador: `incident.controller.ts` — Servicio: `incident.service.ts`

| Método | Ruta | Auth | Rol | Validador | Descripción |
|--------|------|------|-----|-----------|-------------|
| `GET` | `/api/incidents` | ✅ | — | — | Lista incidencias. Usuarios ven solo las suyas; ADMIN ve todas. |
| `GET` | `/api/incidents/stats` | ✅ | — | — | Conteo de incidencias agrupadas por estado. |
| `GET` | `/api/incidents/:id` | ✅ | — | — | Detalle de una incidencia. |
| `POST` | `/api/incidents` | ✅ | — | `createIncidentSchema` | Reporta una nueva incidencia. |
| `PATCH` | `/api/incidents/:id` | ✅ | ADMIN | `updateIncidentSchema` | Actualiza estado, severidad, resolución. `resolvedAt` se establece automáticamente al cambiar a `resolved` o `closed`. |
| `DELETE` | `/api/incidents/:id` | ✅ | ADMIN | — | Elimina una incidencia. |

---

## Flujos de Negocio

### Autenticación

1. **Registro** (`POST /api/auth/register`):
   - Valida datos con Zod (email, nombre, contraseña, carrera)
   - Hashea la contraseña con bcrypt (10 salt rounds)
   - Crea el usuario en DB
   - Genera JWT con `userId` y `role`
   - Envía email con código de verificación de 6 dígitos
   - Devuelve `{ token, user }`

2. **Login** (`POST /api/auth/login`):
   - Acepta email o nombre como identificador
   - Busca usuario por email O por nombre
   - Verifica contraseña con bcrypt.compare
   - Genera JWT configurable (default 24h de expiración)
   - Devuelve `{ token, user }`

3. **Cambio de contraseña** (`PUT /api/auth/password`):
   - Requiere autenticación
   - Verifica contraseña actual antes de actualizar

4. **Recuperación de contraseña** (3 endpoints):
   - `forgot-password`: genera código aleatorio de 6 dígitos, lo guarda en `PasswordReset` con TTL de 15 minutos, envía email HTML
   - `verify-code`: verifica que el código existe, no está expirado ni usado
   - `reset-password`: en una transacción, actualiza el hash de la contraseña y marca el código como usado

### Ciclo Solicitud-Préstamo-Devolución

1. **Estudiante crea solicitud** (`POST /api/requests`):
   - Envía `items[]` con `toolId`, `qty`, `startDate`, `dueDate`
   - Validaciones:
     - Solo estudiantes pueden crear solicitudes
     - Cada herramienta debe tener stock disponible suficiente
     - La carrera del estudiante debe estar incluida en el array `careers` de la herramienta
     - El período solicitado no debe exceder `maxDays` de la herramienta
     - El rol del usuario debe ser >= `minRole` de la herramienta
   - Si todo es válido, crea `Request` + `RequestItem`s
   - Notifica a todos los usuarios con rol COORDINATOR y ADMIN

2. **Coordinador aprueba** (`PATCH /api/requests/:id/approve`):
   - Valida que la solicitud esté en estado PENDING
   - Ejecuta una transacción Prisma que:
     - Crea registros `Loan` por cada `RequestItem`
     - Decrementa `Tool.available` por cada unidad prestada
     - Actualiza `Tool.status` a `IN_USE` si `available` llega a 0
     - Crea registros `Movement` con tipo `LOAN` para cada préstamo
     - Actualiza `Request.status` a `APPROVED`
     - Crea `RequestReview` con acción `APPROVED`
   - Notifica al estudiante que su solicitud fue aprobada

3. **Coordinador rechaza** (`PATCH /api/requests/:id/reject`):
   - Actualiza `Request.status` a `REJECTED`
   - Crea `RequestReview` con acción `REJECTED` y comentario opcional
   - Notifica al estudiante

4. **Préstamo directo** (`POST /api/loans`):
   - Permite a coordinadores crear préstamos sin solicitud previa
   - Mismas validaciones de stock y acceso
   - Crea Loan + Movement en transacción

5. **Devolución** (`PATCH /api/loans/:id/return`):
   - Marca `Loan.status` como `RETURNED`
   - Registra `returnDate`
   - Incrementa `Tool.available`
   - Si `available > 0`, restaura `Tool.status` a `AVAILABLE`
   - Crea `Movement` con tipo `RETURN`
   - Notifica al usuario

6. **Detección de morosidad** (servicio `loan.service.ts`):
   - Busca préstamos con status `ACTIVE` y `dueDate` vencida
   - Los marca como `OVERDUE`
   - Crea `Movement` con tipo `OVERDUE`
   - Envía notificación al usuario moroso

### Control de Stock

- El campo `available` en `Tool` se gestiona atómicamente dentro de transacciones Prisma
- Al crear un préstamo: `available = available - qty`
- Al devolver: `available = available + qty`
- `Tool.status` se sincroniza automáticamente:
  - `AVAILABLE` ↔ `available > 0` (se restaura al devolver)
  - `IN_USE` ↔ `available === 0`
  - El estado `MAINTENANCE` solo puede asignarse manualmente si no hay préstamos activos

### Visibilidad por Rol y Carrera

- **minRole**: Cada herramienta define un rol mínimo necesario para verla/solicitarla:
  - `STUDENT`: visible para todos
  - `TEACHER`: visible solo para TEACHER, COORDINATOR y ADMIN
  - `COORDINATOR`: visible solo para COORDINATOR y ADMIN
  - Filtrado automático en `GET /api/tools`

- **careers**: Cada herramienta define un array de carreras que pueden acceder a ella
  - Validado al crear solicitudes y préstamos directos
  - Un estudiante de Mecánica no puede solicitar herramientas marcadas solo para Electricidad

---

## Middleware

### `auth` (`src/middleware/auth.ts`)
- Extrae el token Bearer del header `Authorization`
- Verifica el JWT con la clave secreta
- Inyecta `req.userId` y `req.userRole` en la request
- Responde 401 si el token falta, es inválido o expiró

### `requireRole(...roles: UserRole[])` (`src/middleware/roles.ts`)
- Factory function que retorna middleware
- Verifica que `req.userRole` esté incluido en la lista de roles permitidos
- Responde 403 si el rol no está autorizado

### `validate(schema: ZodSchema)` (`src/middleware/validate.ts`)
- Parsea `req.body` contra un esquema Zod
- En caso de éxito, reemplaza `req.body` con los datos parseados (seguros)
- En caso de error Zod, responde 400 con los detalles de validación

### `validateQuery(schema: ZodSchema)` (`src/middleware/validate.ts`)
- Similar a `validate` pero para `req.query`

### `errorHandler` (`src/middleware/errorHandler.ts`)
- Manejador global de errores (middleware de Express de 4 parámetros)
- Tipos de errores capturados:
  - `AppError` — error personalizado con código HTTP específico
  - `PrismaClientKnownRequestError`:
    - `P2002` (unique constraint violation) → 409
    - `P2025` (record not found) → 404
    - `P2003` (foreign key violation) → 409
  - `ZodError` — errores de validación → 400
  - Errores no clasificados → 500

---

## Sistema de Notificaciones

Las notificaciones se almacenan en la tabla `Notification` y se consultan via API. Cada notificación tiene tipo (`ALERT`, `REMINDER`, `INFO`), estado de lectura, y un deep link opcional.

### Eventos que generan notificaciones

| Evento | Destinatario | Tipo | Descripción |
|--------|-------------|------|-------------|
| Nueva solicitud creada | Todos los COORDINATOR y ADMIN | `ALERT` | "Nueva solicitud de {studentName}" |
| Solicitud aprobada | Estudiante solicitante | `INFO` | "Tu solicitud ha sido aprobada" |
| Solicitud rechazada | Estudiante solicitante | `ALERT` | "Tu solicitud ha sido rechazada" + motivo |
| Préstamo devuelto | Usuario del préstamo | `INFO` | "Préstamo de {toolName} devuelto" |
| Préstamo vencido | Usuario moroso | `ALERT` | "Tienes un préstamo vencido" |

### Función `notifyCoordinators()`
- Busca todos los usuarios con rol COORDINATOR o ADMIN
- Crea una notificación para cada uno
- Usa `createMany` para inserción eficiente

---

## Integración de Correo

### Configuración
- **Servicio**: Brevo (Sendinblue) SMTP
- **Host**: `smtp-relay.brevo.com`
- **Puerto**: `587`
- **Auth**: usuario y contraseña SMTP desde variables de entorno

### Templates HTML
- **Código de verificación**: enviado al registrarse. Incluye nombre del usuario y código de 6 dígitos con diseño responsivo.
- **Código de recuperación**: enviado en forgot-password. Mismo diseño con código destacado.

### Manejo de errores
- Los fallos de envío de email se capturan y registran con `console.error`
- Son **no-bloqueantes**: el servidor continúa su flujo normal incluso si el email falla

---

## Auditoría (Movements)

Cada operación sobre herramientas genera un registro inmutable en la tabla `Movement`.

### Tipos de movimiento

| Tipo | Cuándo se crea |
|------|----------------|
| `LOAN` | Al aprobar una solicitud o crear préstamo directo |
| `RETURN` | Al procesar una devolución |
| `OVERDUE` | Cuando un préstamo se marca como vencido automáticamente |
| `MAINTENANCE` | Cuando se cambia el estado de una herramienta a mantenimiento |
| `RESERVED` | Cuando se reserva una herramienta |

Cada movimiento registra:
- El usuario que realizó la acción
- La herramienta afectada
- El préstamo asociado (si aplica)
- Una descripción legible del evento
- La fecha exacta del movimiento

---

## Seguridad

- **Contraseñas**: hasheadas con bcrypt (10 salt rounds)
- **Autenticación**: JWT firmado con secreto configurable, expiry configurable
- **Autorización**: middleware `requireRole()` en todos los endpoints protegidos
- **Validación de entrada**: Zod schemas en todos los endpoints de mutación y query params
- **Control por carrera**: herramientas restringidas a carreras específicas
- **Control por rol mínimo**: `minRole` filtra herramientas por nivel de usuario
- **Prevención de SQL injection**: Prisma ORM usa consultas parametrizadas
- **CORS**: restringido al origen del frontend configurado
- **Transacciones atómicas**: Prisma `$transaction` para operaciones multi-paso (crear préstamo + decrementar stock + crear movimiento)
- **Protección de borrado**: no se puede eliminar una herramienta con préstamos activos
- **Errores controlados**: `AppError` con mensajes seguros, sin exponer detalles internos

---

## Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `DATABASE_URL` | *(requerido)* | Cadena de conexión MySQL (`mysql://user:pass@host:port/db?sslaccept=strict`) |
| `JWT_SECRET` | *(requerido, min 16 chars)* | Secreto para firmar tokens JWT |
| `JWT_EXPIRES_IN` | `24h` | Tiempo de expiración del token |
| `PORT` | `3001` | Puerto del servidor |
| `NODE_ENV` | `development` | Entorno de ejecución |
| `FRONTEND_URL` | `https://rema-lilac.vercel.app/` | Origen permitido por CORS |
| `EMAIL_HOST` | `smtp-relay.brevo.com` | Servidor SMTP |
| `EMAIL_PORT` | `587` | Puerto SMTP |
| `EMAIL_USER` | `""` | Usuario SMTP |
| `EMAIL_PASS` | `""` | Contraseña SMTP |
| `EMAIL_FROM` | `noreply@rema.edu.gt` | Dirección remitente |

---

## Instalación y Ejecución

### Local

**Requisitos previos:**
- Node.js 22+
- MySQL 8 o TiDB Cloud
- npm

**Pasos:**

```bash
# 1. Clonar el repositorio
git clone <repo-url>
cd BackendExpoMel

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
#    Editar .env con los valores correctos
#    Especialmente DATABASE_URL apuntando a tu base de datos

# 4. Generar Prisma Client
npx prisma generate

# 5. Aplicar migraciones
npx prisma migrate deploy

# 6. (Opcional) Sembrar datos de prueba
npm run db:seed

# 7. Iniciar servidor en modo desarrollo
npm run dev
```

El servidor se iniciará en `http://localhost:3001`.

### Docker

**Requisitos previos:**
- Docker y Docker Compose

**Pasos:**

```bash
# 1. Construir y levantar servicios
docker compose up --build -d

# 2. (Opcional) Sembrar datos de prueba dentro del contenedor
docker compose exec app npm run db:seed

# 3. Ver logs
docker compose logs -f app

# 4. Detener servicios
docker compose down
```

El servidor se iniciará en `http://localhost:3001`.

**Nota sobre docker-compose.yml:**
El archivo `docker-compose.yml` incluye dos servicios:
- `db`: MySQL 8 en puerto `3307`
- `app`: La aplicación apunta a TiDB Cloud (según `DATABASE_URL` configurada)

---

## Scripts Disponibles

| Script | Comando | Descripción |
|--------|---------|-------------|
| `dev` | `tsx watch src/index.ts` | Desarrollo con hot-reload |
| `build` | `tsc` | Compila TypeScript a JavaScript |
| `start` | `node dist/index.js` | Inicia servidor en producción |
| `db:migrate` | `prisma migrate dev` | Ejecuta migraciones pendientes (desarrollo) |
| `db:seed` | `tsx prisma/seed.ts` | Siembra datos de prueba |
| `db:reset` | `prisma migrate reset --force` | Reinicia BD: drop → migrate → seed |
| `db:studio` | `prisma studio` | Abre interfaz gráfica de Prisma Studio |
| `db:generate` | `prisma generate` | Regenera Prisma Client |

---

## Datos de Semilla

El archivo `prisma/seed.ts` crea los siguientes datos de prueba:

- **3 Carreras**: Computación e Informática, Mecánica Automotriz, Electricidad y Electrónica
- **3 Categorías**: Computación, Mecánica, Electricidad
- **2 Talleres**: Taller de Mecánica Automotriz, Taller de Electricidad
- **5 Usuarios**: 1 Admin, 1 Coordinador, 3 Estudiantes (uno por carrera)
- **32 Herramientas**: distribuidas en las 3 categorías con códigos únicos, cantidades, marcas y estados variados
- **4 Préstamos de ejemplo**: 1 activo, 1 devuelto, 1 vencido, 1 próximo a vencer
- **3 Solicitudes de ejemplo**: 1 aprobada, 1 pendiente, 1 rechazada
- **Favoritos**: herramientas marcadas como favoritas por estudiantes
- **Notificaciones**: notificaciones de ejemplo para cada usuario
- **Código de verificación**: pre-sembrado para pruebas (`123456` para `clarence.hernandez@emilianisomascos.edu.gt`)

---

## Credenciales de Prueba

| Rol | Email | Contraseña |
|-----|-------|------------|
| **Admin** | `supportrema@gmail.com` | `123456` |
| **Coordinador** | `educacionvirtual@emilianisomascos.edu.gt` | `123456` |
| **Estudiante (Computación)** | `clarence.hernandez@emilianisomascos.edu.gt` | `123456` |
| **Estudiante (Mecánica)** | `maria.lopez@emilianisomascos.edu.gt` | `123456` |
| **Estudiante (Electricidad)** | `pedro.ramirez@emilianisomascos.edu.gt` | `123456` |

> **Código de verificación/recuperación**: Para el usuario `clarence.hernandez@...`, el código pre-sembrado es `123456`.

---

## Licencia

Este proyecto está bajo la licencia MIT. Ver archivo `LICENSE` para más detalles.
