# Bookify — Documentación del Backend

Bienvenido a la documentación técnica del backend de **Bookify**, un proyecto de ciclo superior DAM.

---

## Tecnologías utilizadas

* **Node.js** + **Express**
* **Prisma ORM** con **Turso (libSQL)**
* **JWT** para autenticación
* **Axios** para consumo de APIs externas
* **Express-validator** para validación de datos

---

## Estructura del proyecto

* `src/controllers/` — Lógica de controladores
* `src/services/` — Servicios con lógica de negocio
* `src/routes/` — Rutas API
* `src/middlewares/` — Middlewares de seguridad y validación
* `src/database/` — Conexión Prisma a Turso
* `src/utils/` — Utilidades (notificaciones, etc.)

---

## Autenticación

**Endpoints:**

* `POST /api/auth/register`
* `POST /api/auth/login`
* `GET /api/users/profile` (usuario logueado)

**Middleware:** `isAuthenticate`

---

## Libros

**Endpoints:**

* `GET /api/books` — Listado de libros
* `GET /api/books/:id` — Detalle de libro
* `POST /api/books` — Crear libro (admin)
* `PUT /api/books/:id` — Editar libro (admin)
* `DELETE /api/books/:id` — Eliminar libro (admin)
* `POST /api/books/import` — Importar desde Open Library

**Validaciones:** `bookValidation`, `bookImportValidation`

**Modelo:** `Book`

---

## Clubs de lectura

**Endpoints:**

* `GET /api/clubs` — Clubs donde participa el usuario
* `GET /api/clubs/:id` — Detalle de club
* `POST /api/clubs` — Crear club (cualquier usuario)
* `PATCH /api/clubs/:id` — Editar club (admin del club)
* `DELETE /api/clubs/:id` — Eliminar club (admin del club)
* `POST /api/clubs/:id/join` — Unirse a club
* `POST /api/clubs/:id/leave` — Salir del club
* `PATCH /api/clubs/:id/members/:memberId/role` — Delegar admin

**Modelo:** `Club`, `ClubMember`

**Middleware:** `isAuthenticate`, permisos por club

---

## Votación de libro del mes

**Endpoints:**

* `POST /api/clubs/:id/books` — Proponer libro
* `GET /api/clubs/:id/books` — Listar libros del club
* `PATCH /api/clubs/:id/books/:bookId/select` — Marcar como libro del mes

**Modelo:** `ClubBook`

---

## Comentarios en clubs (foro interno)

**Modelo:** `ClubMessage`

* `id`, `idUser`, `idClub`, `message`, `createdAt`
* Se mostrarán ordenados por `createdAt`

---

## Notificaciones internas

**Modelo:** `Notification`

* `id`, `idUser`, `message`, `read`, `createdAt`

**Endpoints:**

* `GET /api/notifications` — Listar notificaciones
* `PATCH /api/notifications/:id/read` — Marcar como leída

**Eventos que generan notificaciones:**

* Delegación de admin
* Selección del libro del mes
* Nuevo miembro en el club

---

## Integración con Open Library

**Endpoints:**

* `GET /api/external-books/search?title=...` — Buscar libros por título
* `POST /api/books/import` — Importar libro seleccionado

**Tecnología:** `axios`

---

## Importación desde CSV (pendiente)

Planificado:

* `POST /api/books/import-csv`
* Subida de archivo + parseo con `csv-parse`

---

## Funcionalidades futuras

* Paginación en listados
* Seguimiento de lectura (estado por usuario)
* Etiquetas y filtros personalizados
* Historial de actividad reciente

---

> Esta wiki está en construcción. Se irá actualizando a medida que se completen funcionalidades.
