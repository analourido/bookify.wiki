Bookify es un proyecto de ciclo superior DAM para gestionar libros, clubs de lectura y comunidad.

---

## Tecnologías Utilizadas

* **Node.js + Express** — Backend principal
* **Prisma ORM + Turso (libSQL)** — Base de datos relacional
* **JWT** — Autenticación segura
* **Axios** — Consumo de APIs externas (Open Library)
* **Express-validator** — Validación de datos
* **React + Vite** — Frontend (proyecto DAM)
* **Tailwind CSS** — Estilizado frontend

---

## Estructura del Proyecto

```
src/
│
├── controllers/      → Lógica de controladores
├── services/         → Lógica de negocio (servicios)
├── routes/           → Definición de rutas API
├── middlewares/      → Middlewares de seguridad y validación
├── database/         → Conexión Prisma con Turso
├── utils/            → Utilidades generales (notificaciones, etc.)
└── ...
```

---

## Autenticación

### Endpoints

* **POST** `/api/auth/register` — Registro de usuarios
* **POST** `/api/auth/login` — Login y obtención de token JWT
* **GET** `/api/users/profile` — Perfil del usuario autenticado

### Middleware

* **isAuthenticate** — Verifica JWT en las rutas protegidas

---

## Libros

### Endpoints

* **GET** `/api/books` — Listado de libros
* **GET** `/api/books/:id` — Detalle de libro (con reseñas y media de puntuación)
* **POST** `/api/books` — Crear libro (solo admin)
* **PUT** `/api/books/:id` — Editar libro (solo admin)
* **DELETE** `/api/books/:id` — Eliminar libro (solo admin)
* **POST** `/api/books/import` — Importar libro desde Open Library

### Validaciones

* `bookValidation`
* `bookImportValidation`

### Modelo

* **Book**:

  * id, title, author, genre, description, coverUrl, publishedAt
  * idUser, idCategory
  * averageRating (calculado en backend)
  * reviews: lista de reseñas

---

## Clubs de Lectura

### Endpoints

* **GET** `/api/clubs` — Listado de clubs donde participa el usuario
* **GET** `/api/clubs/:id` — Detalle del club (miembros, libros, chat)
* **POST** `/api/clubs` — Crear club (cualquier usuario)
* **PATCH** `/api/clubs/:id` — Editar club (admin del club)
* **DELETE** `/api/clubs/:id` — Eliminar club (admin del club)
* **POST** `/api/clubs/:id/join` — Unirse a club
* **POST** `/api/clubs/:id/leave` — Salir del club
* **PATCH** `/api/clubs/:id/members/:memberId/role` — Delegar admin

### Modelo

* **Club**:

  * id, name, description, createdAt, updatedAt
  * idUser (admin)
  * members: lista de miembros
  * books: lista de libros propuestos

* **ClubMember**:

  * id, idClub, idUser, role ("admin" | "member")

### Middleware

* **isAuthenticate** — Rutas protegidas
* **isClubAdmin** — Rutas restringidas al admin del club

---

## Funcionalidad de Libro del Mes

### Endpoints

* **PATCH** `/api/clubs/:id/books/:bookId/select` — Marcar libro como libro del mes

### Modelo

* **ClubBook**:

  * id, idClub, idBook, selected (boolean), month (YYYY-MM)

---

## Gestión de Libros en Clubs

* Cada club puede tener libros propuestos por el admin.
* Solo el admin puede marcar el libro del mes.
* Los miembros pueden ver la lista de libros propuestos y acceder a su detalle.

### Endpoints

* **POST** `/api/clubs/:id/books` — Añadir libro al club (solo admin)
* **DELETE** `/api/clubs/:id/books/:bookId` — Eliminar libro del club (solo admin)
* **GET** `/api/clubs/:id/books` — Listar libros propuestos del club

---

## Chat del Club

### Modelo

* **ClubMessage**:

  * id, idUser, idClub, message, createdAt

### Endpoints

* **GET** `/api/clubs/:id/messages` — Obtener mensajes del club
* **POST** `/api/clubs/:id/messages` — Enviar mensaje al club

---

## Notificaciones Internas

### Modelo

* **Notification**:

  * id, idUser, message, read, createdAt

### Endpoints

* **GET** `/api/notifications` — Listar notificaciones
* **PATCH** `/api/notifications/:id/read` — Marcar como leída

### Eventos que generan notificaciones

* Delegación de admin
* Selección del libro del mes
* Nuevo miembro en el club

---

## Búsqueda de Clubs

* **GET** `/api/clubs?search=...` — Búsqueda de clubs por nombre (insensitive)

---

## Reseñas de Libros

### Modelo

* **Review**:

  * idUser, idBook, content, rating, createdAt

### Endpoints

* **POST** `/api/books/:id/review` — Crear reseña

---

## Listas de Lectura Personalizadas

### Endpoints

* **GET** `/api/my-reading-list` — Ver listas de lectura del usuario
* **POST** `/api/my-reading-list` — Crear lista de lectura
* **POST** `/api/my-reading-list/:id/books` — Añadir libro a la lista
* **DELETE** `/api/my-reading-list/:id` — Eliminar lista

### Modelo

* **ReadingList**:

  * id, name, idUser, createdAt, books\[]
* **ReadingListBook**:

  * id, idReadingList, idBook

---

## Estado de Lectura

* Marcar libros como "leyendo", "pendiente", "leído"
* Mostrar progreso y estado de lectura por usuario

---

## Integración con Open Library

* **GET** `/api/external-books/search?title=...` — Buscar libros por título
* **POST** `/api/books/import` — Importar libro

---

## Funcionalidades Futuras

* Paginación y filtros avanzados
* Estadísticas de lectura por usuario y club
* Recomendaciones personalizadas
* Importación de libros desde CSV
* Métricas y analíticas para admins

---

## Notas Técnicas

* `fetchAPI` gestiona errores JSON y status 401 (redirige a login)
* Roles: admin (global), club-admin y member
* Validaciones implementadas con `express-validator`
* Implementaciones frontend:

  * Selector de club en BookDetail para añadir libro al club (solo admins)
  * Visualización del libro del mes destacado
  * Botones para unirse, salir y gestionar el club
  * Chat del club
  * Buscador de clubs
  * Listas de lectura personalizadas

