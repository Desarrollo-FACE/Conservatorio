# Sistema de Gestión Académica y Administrativa: Conservatorio de Música Laurencia Contreras (UBB)

Aplicación web cliente-servidor compuesta por una API RESTful en Node.js, Express 5, TypeORM y PostgreSQL, junto con un cliente web multipágina (MPA) desarrollado con Vite 8, JavaScript (ES Modules y Web Components) y Bootstrap 5.3. El sistema administra personas, usuarios y roles, docentes, alumnos, apoderados, cursos, inscripciones y calificaciones, matrículas por período, beneficios, agrupaciones musicales y préstamos de instrumentos.

---

## 1. Stack Tecnológico y Requisitos

| Capa | Tecnología / Paquete | Versión | Detalles |
| :--- | :--- | :--- | :--- |
| Entorno de ejecución | Node.js | `24.24.0` | ES Modules (`"type": "module"`), npm |
| Base de datos | PostgreSQL | `17.5` | Local, Docker (`postgres:17.5-alpine`) o Supabase (Session Pooler) |
| Backend HTTP | `express` | `^5.2.1` | API REST bajo `/api` y servicio estático de `frontend/dist` |
| ORM | `typeorm` | `^1.1.1` | 15 entidades declaradas con `EntitySchema` |
| Driver PostgreSQL | `pg` | `^8.23.0` | Soporte SSL configurable y automático para Supabase |
| Validación | `joi` | `^18.2.8` | Validación de entrada con `abortEarly: false` |
| Autenticación | `jsonwebtoken` / `bcrypt` / `cookie-parser` | `^9.0.3` / `^6.0.0` / `^1.4.7` | JWT por cookie `httpOnly` o header `Authorization: Bearer` |
| Utilidades backend | `dotenv` / `morgan` / `multer` / `xlsx` | `^17.4.2` / `^1.12.0` / `^2.5.0` / `^0.18.5` | Carga de entorno, logging HTTP y soporte de Excel |
| Desarrollo backend | `nodemon` | `^3.1.14` | Recarga automática durante desarrollo |
| Empaquetador frontend | `vite` | `^8.3.0` | Configuración MPA con 7 entradas Rollup |
| UI frontend | `bootstrap` / `@popperjs/core` | `^5.3.8` / `^2.11.8` | Soporte de temas claro y oscuro vía `data-bs-theme` |
| Tablas frontend | `datatables.net-bs5` / `jquery` | `^3.0.3` / `^4.0.0` | Tablas dinámicas con paginación y filtrado |

---

## 2. Arquitectura y Estructura del Repositorio

```text
Conservatorio/
├── .env.example                 # Plantilla de variables para Docker o entorno raíz
├── docker-compose.yml           # Servicios backend, frontend y database (perfil local-db)
├── DESIGN.md                    # Tokens de color WCAG 2.1 AA, tipografía y reglas de UI
├── backend/
│   ├── Dockerfile               # Imagen node:24.24.0-alpine
│   ├── package.json
│   └── src/
│       ├── index.js             # Punto de entrada: Express, rutas /api, dist estático y arranque
│       ├── config/
│       │   ├── configEnv.js     # Resolución ordenada de .env (backend/.env -> .env -> process.env)
│       │   ├── configDB.js      # DataSource de TypeORM, SSL y bucle de reintentos connectDB()
│       │   └── initialSetup.js  # Cuenta admin inicial, catálogos base y seed condicional
│       ├── controllers/         # Validación Joi, reglas de autorización de dominio y mapeo HTTP
│       ├── handlers/
│       │   └── responseHandlers.js  # Formatos JSON estándar (Success, Client error, Server error)
│       ├── middleware/
│       │   └── auth.middleware.js   # Verificación JWT, consulta en tiempo real y guards por rol
│       ├── models/              # 15 entidades TypeORM (EntitySchema)
│       ├── routes/              # Enrutadores Express montados en index.routes.js bajo /api
│       ├── services/            # Consultas y reglas de negocio con repositorios TypeORM
│       └── validations/         # Esquemas Joi por recurso y rut.helper.js (Módulo 11)
└── frontend/
    ├── .env.example             # VITE_BACKEND_URL opcional para proxy de Vite fuera de Docker
    ├── Dockerfile               # Imagen node:24.24.0-alpine
    ├── package.json
    ├── vite.config.js           # 7 entradas MPA y proxy /api en desarrollo
    ├── css/style.css            # Estilos globales, sidebar colapsable y tokens dark/light
    ├── js/
    │   ├── auth-state.js        # Caché sessionStorage y deduplicación de GET /api/auth/me
    │   ├── components/
    │   │   ├── Navbar.js        # Custom Element <app-navbar>, logout y toggle de tema
    │   │   └── Sidebar.js       # Custom Element <app-sidebar> colapsable con flyout
    │   ├── utils/
    │   │   ├── formatters.js    # Utilidades de formato
    │   │   ├── theme.js         # Control de data-bs-theme y persistencia en localStorage
    │   │   └── toast.js         # Notificaciones toast
    │   └── *.js                 # Lógica específica de cada vista HTML
    ├── public/                  # Activos estáticos (favicon, íconos, imágenes institucionales)
    └── *.html                   # 7 vistas MPA (index, login, usuarios, alumnos, buscar-alumno, cursos, curso-alumnos)
```

### Capas del Backend

1. `routes/`: monta todos los sub-enrutadores bajo el prefijo global `/api` mediante `routerApi(app)` en `backend/src/routes/index.routes.js` y aplica `authMiddleware` y guards de rol (`esAdmin`, `esDocenteOAdmin`).
2. `middleware/auth.middleware.js`: valida la firma y expiración del JWT, consulta la persona y sus relaciones en PostgreSQL en cada petición y adjunta `req.usuario`.
3. `controllers/`: valida `req.body` usando esquemas Joi con `{ abortEarly: false }`, aplica restricciones de dominio (como verificar el docente titular de un curso o proteger al administrador principal), traduce códigos de error de PostgreSQL (`23505` unicidad a `409`, `23503` clave foránea `RESTRICT` a `409`) y emite respuestas uniformes mediante `responseHandlers.js`.
4. `services/`: encapsula la lógica de negocio y el acceso a datos sobre `AppDataSource`.
5. `models/`: define las 15 entidades con `new EntitySchema(...)`, incluyendo columnas, restricciones `UNIQUE` y acciones `onDelete`.

### Integración Backend y Frontend en Producción

En `backend/src/index.js`, al iniciar el proceso Express verifica si existe `frontend/dist`. Cuando el directorio está presente, registra `express.static(frontendDistPath, { extensions: ["html"] })` y responde `index.html` en `/`. De esta forma el mismo servidor Node.js sirve tanto la API (`/api/*`) como las páginas compiladas (accesibles con o sin extensión `.html`, por ejemplo `/cursos.html` o `/cursos`), evitando problemas de CORS entre orígenes distintos.

### Arquitectura del Frontend (MPA en Vite)

* **Entradas Rollup (`frontend/vite.config.js`):** `index.html`, `login.html`, `usuarios.html`, `alumnos.html`, `buscar-alumno.html`, `cursos.html` y `curso-alumnos.html`.
* **Web Components reutilizables:**
  * `<app-navbar>` (`frontend/js/components/Navbar.js`): cabecera institucional, menú desplegable del usuario, cierre de sesión y botón `#btnToggleTheme` para alternar tema claro/oscuro.
  * `<app-sidebar>` (`frontend/js/components/Sidebar.js`): menú lateral filtrado según roles (`admin` y `docente`). En escritorio (`>= 768px`) alterna entre `220px` (expandido) y `64px` (contraído, con submenú flotante lateral y acordeones bloqueados); en móvil (`< 768px`) opera como cajón superpuesto. El estado colapsado se guarda en `sessionStorage` (`conservatorio_sidebar_collapsed`).
* **Estado de sesión (`frontend/js/auth-state.js`):** almacena la copia del perfil en `sessionStorage` (`conservatorio_auth_user`) y reutiliza una promesa en curso (`inFlightAuthPromise`) para deduplicar llamadas simultáneas a `GET /api/auth/me` cuando `<app-navbar>`, `<app-sidebar>` y la vista principal se montan a la vez.
* **Sistema de temas (`frontend/js/utils/theme.js`):** alterna `data-bs-theme="light"` y `data-bs-theme="dark"` en `<html>` persistiendo la preferencia en `localStorage` (`conservatorio_theme`). Cada una de las 7 vistas HTML incluye un script inline en `<head>` para aplicar el tema guardado antes del render inicial y evitar parpadeo visual (FOUC). Los tokens de color, contraste WCAG 2.1 AA, tipografía y pautas de accesibilidad se documentan en [DESIGN.md](DESIGN.md).

---

## 3. Autenticación, Sesiones y Control de Acceso (RBAC)

### Flujo de Autenticación

1. El cliente envía `POST /api/auth/login` con `rut` y `password`.
2. `auth.service.js` busca el usuario por RUT normalizado, verifica la contraseña con `bcrypt.compare` y comprueba que `usuario.activo !== false`.
3. Se genera un JWT con expiración de `8h` cuyo payload contiene únicamente los identificadores mínimos: `{ id_usuario, id_persona }`.
4. El controlador envía el token en dos vías:
   * Cookie `auth` con opciones `{ httpOnly: true, maxAge: 28800000, sameSite: "lax" }`.
   * Campo `data.token` en la respuesta JSON (para clientes API).
5. `authMiddleware` acepta indistintamente la cookie `auth` o el encabezado `Authorization: Bearer <token>`.

### Resolución de Roles en Tiempo Real

En cada petición protegida, `authMiddleware` consulta la tabla `personas` con las relaciones `usuario`, `administrador`, `docente` y `alumno`:

* Si la persona no existe en base de datos, responde `401`.
* Si `persona.usuario.activo === false`, responde `403`.
* Calcula dinámicamente `req.usuario.roles` (`"admin"`, `"docente"`, `"alumno"`) junto con `id_docente` e `id_alumno`.

Este diseño asegura que la desactivación de una cuenta o la modificación de sus roles surta efecto inmediato en la siguiente petición, sin depender de listas de revocación de cookies.

### Invariantes de Seguridad del Rol `admin`

En `backend/src/controllers/usuario.controller.js` se imponen estas reglas:

* No se permite asignar el rol `admin` al crear un usuario nuevo (`403`).
* No se permite otorgar el rol `admin` al editar usuarios que no sean el administrador principal (`403`).
* No se permite quitar el rol `admin` ni eliminar la cuenta del administrador principal (`admin@admin.com`) (`403`).
* Ningún administrador puede eliminarse a sí mismo (`403`).

---

## 4. Modelo de Datos y Persistencia

### Diagrama Entidad-Relación

```mermaid
erDiagram
    personas {
        int id_persona PK
        varchar rut UK
        varchar nombres
        varchar apellido_paterno
        varchar apellido_materno
        varchar email
        varchar telefono
        varchar direccion
        date fecha_nacimiento
        varchar nacionalidad
        timestamp created_at
        timestamp updated_at
    }
    usuarios {
        int id_usuario PK
        int id_persona FK, UK
        varchar password
        boolean activo
        timestamp created_at
        timestamp updated_at
    }
    administradores {
        int id_administrador PK
        int id_persona FK, UK
        timestamp created_at
        timestamp updated_at
    }
    docentes {
        int id_docente PK
        int id_persona FK, UK
        varchar especialidad
        timestamp created_at
        timestamp updated_at
    }
    alumnos {
        int id_alumno PK
        int id_persona FK, UK
        date fecha_ingreso
        date fecha_retiro
        varchar estado
        timestamp created_at
        timestamp updated_at
    }
    apoderados {
        int id_apoderado PK
        int id_persona FK, UK
        timestamp created_at
        timestamp updated_at
    }
    apoderados_alumnos {
        int id_apoderado PK, FK
        int id_alumno PK, FK
        varchar parentesco
        timestamp created_at
        timestamp updated_at
    }
    instrumentos {
        int id_instrumento PK
        varchar nombre UK
        varchar descripcion
        timestamp created_at
        timestamp updated_at
    }
    cursos {
        int id_curso PK
        int id_docente FK
        int id_instrumento FK
        varchar codigo
        varchar nombre
        varchar descripcion
        varchar tipo
        varchar nivel
        int year
        int periodo
        timestamp created_at
        timestamp updated_at
    }
    alumnos_cursos {
        int id_curso PK, FK
        int id_alumno PK, FK
        varchar estado
        decimal nota_final
        int asistencia
        timestamp created_at
        timestamp updated_at
    }
    beneficios {
        int id_beneficio PK
        varchar nombre UK
        timestamp created_at
        timestamp updated_at
    }
    matriculas_alumnos {
        int id_matricula PK
        int id_alumno FK
        int id_beneficio FK
        decimal porcentaje
        int monto
        int meses_totales
        int meses_pagados
        int year
        int periodo
        timestamp created_at
        timestamp updated_at
    }
    agrupaciones {
        int id_agrupacion PK
        int id_docente FK
        varchar nombre UK
        varchar descripcion
        boolean activa
        timestamp created_at
        timestamp updated_at
    }
    matriculas_agrupaciones {
        int id_matricula PK, FK
        int id_agrupacion PK, FK
        timestamp created_at
        timestamp updated_at
    }
    prestamos_alumnos {
        int id_prestamo PK
        int id_alumno FK
        int id_instrumento FK
        date fecha_prestamo
        date fecha_devolucion
        varchar estado
        timestamp created_at
        timestamp updated_at
    }

    personas ||--o| usuarios : "id_persona"
    personas ||--o| administradores : "id_persona"
    personas ||--o| docentes : "id_persona"
    personas ||--o| alumnos : "id_persona"
    personas ||--o| apoderados : "id_persona"
    apoderados ||--o{ apoderados_alumnos : "id_apoderado"
    alumnos ||--o{ apoderados_alumnos : "id_alumno"
    docentes ||--o{ cursos : "id_docente"
    instrumentos ||--o{ cursos : "id_instrumento"
    cursos ||--o{ alumnos_cursos : "id_curso"
    alumnos ||--o{ alumnos_cursos : "id_alumno"
    alumnos ||--o{ matriculas_alumnos : "id_alumno"
    beneficios ||--o{ matriculas_alumnos : "id_beneficio"
    docentes ||--o{ agrupaciones : "id_docente"
    matriculas_alumnos ||--o{ matriculas_agrupaciones : "id_matricula"
    agrupaciones ||--o{ matriculas_agrupaciones : "id_agrupacion"
    alumnos ||--o{ prestamos_alumnos : "id_alumno"
    instrumentos ||--o{ prestamos_alumnos : "id_instrumento"
```

### Integridad Referencial y Restricciones

* **Perfiles por persona (`1:1`):** `usuarios`, `administradores`, `docentes`, `alumnos` y `apoderados` referencian a `personas.id_persona` con restricción `UNIQUE` y `ON DELETE CASCADE`. Una misma persona puede tener más de un rol (por ejemplo, docente y apoderado) sin duplicar su RUT.
* **Protección de registros históricos (`ON DELETE RESTRICT`):** se impide eliminar registros padre mientras existan filas dependientes en `alumnos_cursos`, `apoderados_alumnos`, `matriculas_alumnos`, `matriculas_agrupaciones` y `prestamos_alumnos`. Los controladores capturan el código PostgreSQL `23503` y devuelven `409 Conflict`.
* **Referencias opcionales (`ON DELETE SET NULL`):** `cursos.id_docente`, `cursos.id_instrumento`, `agrupaciones.id_docente` y `matriculas_alumnos.id_beneficio`.
* **Unicidad de matrícula:** `UQ_matricula_alumno_periodo` garantiza como máximo una fila en `matriculas_alumnos` por combinación `(id_alumno, year, periodo)`.
* **Valores de dominio documentados en modelos:**
  * `alumnos.estado`: `Matriculado`, `Egresado`, `Retirado`, `Congelado`.
  * `cursos.tipo`: `instrumento`, `teorico`.
  * `alumnos_cursos.estado`: `Aprobado`, `Reprobado`, `Cursando`, entre otros. `nota_final` es `decimal(3,1)`.
  * `prestamos_alumnos.estado`: `Prestado` (valor por defecto), `Devuelto`, `Pendiente`, `Deudor`.
  * `matriculas_alumnos.meses_totales`: valor por defecto `10`.

### Conexión, Reintentos y Sincronización (`backend/src/config/configDB.js`)

* `connectDB(maxIntentos = 10, esperaMs = 2000)` reintenta la inicialización de TypeORM hasta 10 veces con pausas de 2 segundos para tolerar el arranque simultáneo de PostgreSQL en contenedores.
* `DB_SYNC`: habilita `synchronize` de TypeORM cuando su valor es distinto de `"false"`. En producción debe iniciarse con `DB_SYNC=true` únicamente en el primer despliegue sobre una base vacía, y cambiarse inmediatamente a `DB_SYNC=false` tras crear las tablas.
* `DB_SSL`: se activa automáticamente cuando `DATABASE_URL` o `DB_HOST` contienen `supabase.` (salvo que se fuerce `DB_SSL=false`), o de forma explícita con `DB_SSL=true`. Cuando está activo utiliza `{ rejectUnauthorized: false }`.

### Inicialización y Datos Semilla (`backend/src/config/initialSetup.js`)

Al arrancar el servidor, `createAdmin()` ejecuta tres pasos secuenciales e idempotentes:

1. **Administrador inicial:** verifica la existencia de la persona con correo `admin@admin.com` (RUT `11111111-1`). Si no existe, crea los registros asociados en `personas`, `usuarios` y `administradores`.
2. **Catálogos base:** inserta los registros faltantes de 8 beneficios (`Beca CLC`, `Beca Profesor`, `Beca 3° Miembro`, `Funcionario`, `Nieto Funcionario`, `Hijo Funcionario`, `Alumno UBB`, `Hijo Alumno UBB`) y 11 instrumentos (`Violín`, `Viola`, `Trompeta`, `Flauta traversa`, `Trombón`, `Clarinete`, `Oboe`, `Piano`, `Guitarra`, `Percusión`, `Canto`).
3. **Datos semilla de prueba (`seedDatabase()`):** si la tabla `docentes` tiene `0` registros, carga un conjunto de prueba completo (docentes, alumnos, apoderados, cursos, inscripciones, matrículas, agrupaciones y préstamos). En arranques posteriores, únicamente completa `fecha_devolucion` en préstamos antiguos que no la tengan definida.

> **Seguridad:** las contraseñas iniciales por defecto de desarrollo no se publican en este README. Consúltalas directamente en `backend/src/config/initialSetup.js` para pruebas locales

---

## 5. Variables de Entorno

`backend/src/config/configEnv.js` resuelve el archivo de entorno en este orden de prioridad:

1. `backend/.env`
2. `.env` (en la raíz del repositorio)
3. Variables de entorno del sistema o del contenedor (`process.env`)

### Backend (`backend/.env` o `.env` en raíz)

| Variable | Obligatoria | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `PORT` | No | `3000` | Puerto HTTP en el que escucha Express |
| `JWT_SECRET` | Sí | Ninguno | Clave secreta para firmar y validar tokens JWT (recomendado: cadena aleatoria de al menos 64 caracteres) |
| `DB_SYNC` | No | `true` | `true` sincroniza tablas desde las entidades TypeORM; `false` desactiva `synchronize` |
| `DB_HOST` | Si no hay `DATABASE_URL` | Ninguno | Host de PostgreSQL (`database` en Docker local, `localhost` en instalación local) |
| `DB_PORT` | No | `5432` | Puerto de PostgreSQL |
| `DB_NAME` | Si no hay `DATABASE_URL` | Ninguno | Nombre de la base de datos |
| `DB_USER` | Si no hay `DATABASE_URL` | Ninguno | Usuario de PostgreSQL |
| `DB_PASSWORD` | Si no hay `DATABASE_URL` | Ninguno | Contraseña de PostgreSQL |
| `DB_SSL` | No | Automático | `true` o `false`. Si se omite, se activa automáticamente para hosts `supabase.` |
| `DATABASE_URL` | No | Ninguno | URI completa de conexión (por ejemplo Supabase Session Pooler). Si se define, prevalece sobre `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` y `DB_PASSWORD` |

### Frontend (`frontend/.env`)

| Variable | Obligatoria | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `VITE_BACKEND_URL` | No | `http://backend:3000` | Destino del proxy `/api` en `vite dev`. Solo es necesaria al ejecutar el frontend fuera de Docker |

---

## 6. Guía de Instalación y Ejecución por Entorno

### A. Desarrollo con Docker Compose y PostgreSQL Local

1. Copia `.env.example` a `.env` en la raíz del proyecto y define credenciales locales con `DB_HOST=database` y `JWT_SECRET` generado aleatoriamente (puedes dejar `DATABASE_URL` comentado).
2. Levanta los servicios incluyendo el perfil `local-db`:

```bash
docker compose --profile local-db up --build
```

Servicios disponibles:
* Frontend (Vite): `http://localhost:5173`
* Backend (API): `http://localhost:3000/api`
* PostgreSQL local expuesto al host: `127.0.0.1:5433` (puerto interno `5432`)

### B. Desarrollo con Docker Compose y Supabase (o PostgreSQL Externo)

1. Copia `.env.example` a `.env` y define `DATABASE_URL` apuntando al PostgreSQL externo (en Supabase usa la cadena del **Session Pooler IPv4**, puerto `5432`, ya que el entorno Docker puede no enrutar IPv6 directo).
2. Levanta solo `backend` y `frontend` (sin `--profile local-db`):

```bash
docker compose up --build
```

`configDB.js` detectará el host `supabase.` y habilitará SSL automáticamente.

### C. Desarrollo Local Manual con Node.js (sin Docker)

Requisitos: Node.js `24.x` y una instancia de PostgreSQL `17.5` accesible localmente (o `DATABASE_URL` remota).

1. Configura `.env` en la raíz (o `backend/.env`) con `DB_HOST=localhost` (o tu `DATABASE_URL`).
2. Configura `.env` en `frontend/.env`
   ```env
   VITE_BACKEND_URL=http://localhost:3000
   ```
3. Instala dependencias y levanta ambos servidores en terminales separadas:

```bash
cd backend
npm install
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

### D. Despliegue en Producción en Linux (Ubuntu) sin Docker (PM2 + Nginx + PostgreSQL)

Requisitos en el servidor: `Node.js 24.x`, `PostgreSQL 17.5`, `PM2` y `Nginx`.

1. **Instalar dependencias y compilar el frontend:**

```bash
cd /home/<USUARIO>/Conservatorio
npm --prefix backend ci --omit=dev
npm --prefix frontend ci
npm --prefix frontend run build
```

El último comando genera el directorio `frontend/dist`, que Express detecta y sirve automáticamente junto con `/api`.

2. **Crear `backend/.env` de producción:**

```env
PORT=3000
JWT_SECRET=<JWT_SECRET_64_HEX>
DB_SYNC=true
DB_HOST=localhost
DB_PORT=5432
DB_NAME=<USUARIO_DB>
DB_USER=<USUARIO_DB>
DB_PASSWORD=<PASSWORD_DB>
DB_SSL=false
```

En el primer arranque sobre una base de datos vacía, `DB_SYNC=true` creará las 15 tablas. Una vez confirmada la creación en los logs, edita `backend/.env` a `DB_SYNC=false` y reinicia el proceso con PM2.

3. **Iniciar y persistir el backend con PM2:**

```bash
cd /home/<USUARIO>/Conservatorio/backend
pm2 start src/index.js --name conservatorio-backend
pm2 save
pm2 startup
```

4. **Configurar Nginx como proxy inverso:**

```nginx
server {
    listen <PUERTO_HTTP>;
    server_name <DOMINIO_O_IP>;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Valida y recarga Nginx con `sudo nginx -t && sudo systemctl reload nginx`.

5. **Flujo de actualización tras cambios en el repositorio:**

```bash
cd /home/<USUARIO>/Conservatorio
git pull
```

* **Solo cambios en `frontend/`:** ejecuta `npm --prefix frontend run build`. Express sirve los archivos actualizados desde `frontend/dist`, por lo que no es necesario reiniciar PM2.
* **Cambios en `backend/`, `package.json` o `backend/.env`:** ejecuta `npm --prefix backend ci --omit=dev` (si cambiaron dependencias) y luego `pm2 restart conservatorio-backend`.

---

## 7. Especificación de la API REST (`/api`)

### Formatos de Respuesta Estándar

Definidos en `backend/src/handlers/responseHandlers.js`:

**Éxito (`200`, `201`):**
```json
{
  "message": "Descripción de la operación.",
  "data": {},
  "status": "Success"
}
```

**Error de cliente (`400`, `401`, `403`, `404`, `409`):**
```json
{
  "message": "Descripción del error.",
  "errorDetails": null,
  "status": "Client error"
}
```
Cuando falla una validación Joi, `errorDetails` es un arreglo de objetos `{ "field": "nombre_campo", "message": "Detalle de validación" }`.

**Error interno (`500`):**
```json
{
  "message": "Descripción del error interno.",
  "errorDetails": "Mensaje técnico",
  "status": "Server error"
}
```

> Nota: `GET /api/auth/me` devuelve adicionalmente la propiedad raíz `usuario` junto a `data` con el mismo contenido para mantener compatibilidad con los clientes del frontend.

### Autenticación (`/api/auth`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Público | Valida `rut` y `password`, emite cookie `auth` (`httpOnly`) y retorna `{ usuario, token }` |
| `POST` | `/api/auth/logout` | Autenticado | Elimina la cookie `auth` con los mismos atributos (`httpOnly`, `sameSite: "lax"`) |
| `GET` | `/api/auth/me` | Autenticado | Retorna el perfil y los roles actuales calculados desde la base de datos |

### Personas (`/api/personas`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/personas` | `admin`, `docente` | Lista todas las personas |
| `GET` | `/api/personas/rut/:rut` | `admin`, `docente` | Busca persona por RUT |
| `GET` | `/api/personas/:id` | `admin`, `docente` | Obtiene persona por ID |
| `POST` | `/api/personas` | `admin` | Crea una persona validando RUT y campos requeridos |
| `PATCH` | `/api/personas/:id` | `admin` | Actualiza datos de persona |
| `DELETE` | `/api/personas/:id` | `admin` | Elimina persona (sujeto a integridad referencial `RESTRICT` en perfiles con historial) |

### Usuarios (`/api/usuarios`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/usuarios` | `admin` | Lista cuentas de usuario y sus perfiles asociados |
| `GET` | `/api/usuarios/:id` | `admin` | Obtiene un usuario por ID |
| `POST` | `/api/usuarios` | `admin` | Crea usuario y perfiles. Rechaza asignar rol `admin` (`403`) y duplicidad de `email`/`rut` (`409`) |
| `PATCH` | `/api/usuarios/:id` | `admin` | Actualiza usuario y perfiles. Protege rol `admin` del administrador principal y rechaza otorgar `admin` a terceros (`403`) |
| `DELETE` | `/api/usuarios/:id` | `admin` | Elimina usuario. Rechaza autoeliminación, eliminación de `admin@admin.com` (`403`) y conflictos `23503` (`409`) |

### Alumnos (`/api/alumnos`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/alumnos` | `admin`, `docente` | Lista alumnos |
| `GET` | `/api/alumnos/rut/:rut` | `admin`, `docente` | Busca alumno y ficha por RUT |
| `GET` | `/api/alumnos/:id` | `admin`, `docente` | Obtiene un alumno por ID |
| `POST` | `/api/alumnos` | `admin` | Registra un alumno |
| `PATCH` | `/api/alumnos/:id` | `admin` | Actualiza datos y estado del alumno |
| `DELETE` | `/api/alumnos/:id` | `admin` | Elimina alumno (bloqueado con `409` si tiene cursos, matrículas, apoderados o préstamos) |

### Apoderados (`/api/apoderados`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/apoderados` | `admin`, `docente` | Lista apoderados |
| `GET` | `/api/apoderados/:id` | `admin`, `docente` | Obtiene un apoderado por ID |
| `POST` | `/api/apoderados` | `admin` | Registra un apoderado |
| `POST` | `/api/apoderados/vincular` | `admin` | Vincula un apoderado con un alumno registrando `parentesco` en `apoderados_alumnos` |
| `DELETE` | `/api/apoderados/:idApoderado/alumnos/:idAlumno` | `admin` | Elimina la relación apoderado-alumno |

### Docentes (`/api/docentes`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/docentes` | `admin`, `docente` | Lista docentes |
| `GET` | `/api/docentes/:id` | `admin`, `docente` | Obtiene un docente por ID |
| `POST` | `/api/docentes` | `admin` | Registra un docente (requiere `especialidad`) |
| `PATCH` | `/api/docentes/:id` | `admin` | Actualiza datos del docente |
| `DELETE` | `/api/docentes/:id` | `admin` | Elimina un docente (`cursos.id_docente` y `agrupaciones.id_docente` pasan a `NULL`) |

### Cursos e Inscripciones (`/api/cursos`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cursos` | `admin`, `docente` | `admin` recibe todos los cursos; `docente` recibe únicamente los cursos que dicta |
| `GET` | `/api/cursos/:id` | `admin`, `docente` | Obtiene detalle del curso e inscripciones |
| `POST` | `/api/cursos` | `admin` | Crea curso (`409` si el código ya existe) |
| `PATCH` | `/api/cursos/:id` | `admin` | Actualiza curso (`409` si el código ya existe) |
| `DELETE` | `/api/cursos/:id` | `admin` | Elimina curso (`409` si tiene alumnos inscritos) |
| `POST` | `/api/cursos/:idCurso/alumnos/:idAlumno` | `admin`, `docente` | Inscribe un alumno en el curso (`409` si ya está inscrito, `403` si no cumple regla de inscripción) |
| `PATCH` | `/api/cursos/:idCurso/alumnos/:idAlumno` | `admin`, `docente` | Actualiza `nota_final`, `asistencia` o `estado`. Si quien llama no es `admin`, valida que sea el docente titular del curso (`403`) |
| `DELETE` | `/api/cursos/:idCurso/alumnos/:idAlumno` | `admin`, `docente` | Retira al alumno del curso |

### Matrículas (`/api/matriculas`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/matriculas` | `admin`, `docente` | Lista matrículas |
| `GET` | `/api/matriculas/alumno/:idAlumno` | `admin`, `docente` | Lista historial de matrículas de un alumno |
| `GET` | `/api/matriculas/:id` | `admin`, `docente` | Obtiene una matrícula por ID |
| `POST` | `/api/matriculas` | `admin` | Crea matrícula (restringida por unicidad alumno + año + período) |
| `PATCH` | `/api/matriculas/:id` | `admin` | Actualiza monto, beneficio, porcentaje o meses pagados |
| `DELETE` | `/api/matriculas/:id` | `admin` | Elimina matrícula (sujeto a `RESTRICT` con `matriculas_agrupaciones`) |

### Préstamos de Instrumentos (`/api/prestamos`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/prestamos` | `admin`, `docente` | Lista préstamos |
| `GET` | `/api/prestamos/alumno/:idAlumno` | `admin`, `docente` | Lista préstamos asociados a un alumno |
| `GET` | `/api/prestamos/:id` | `admin`, `docente` | Obtiene un préstamo por ID |
| `POST` | `/api/prestamos` | `admin`, `docente` | Registra un préstamo de instrumento |
| `PATCH` | `/api/prestamos/:id` | `admin`, `docente` | Actualiza estado o fechas del préstamo |
| `DELETE` | `/api/prestamos/:id` | `admin` | Elimina un préstamo |

### Catálogos y Agrupaciones (`/api/instrumentos`, `/api/beneficios`, `/api/agrupaciones`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/instrumentos` | `admin`, `docente` | Lista instrumentos |
| `GET` | `/api/instrumentos/:id` | `admin`, `docente` | Obtiene un instrumento por ID |
| `POST` | `/api/instrumentos` | `admin` | Crea un instrumento |
| `PATCH` | `/api/instrumentos/:id` | `admin` | Actualiza un instrumento |
| `DELETE` | `/api/instrumentos/:id` | `admin` | Elimina un instrumento |
| `GET` | `/api/beneficios` | `admin`, `docente` | Lista beneficios |
| `GET` | `/api/beneficios/:id` | `admin`, `docente` | Obtiene un beneficio por ID |
| `POST` | `/api/beneficios` | `admin` | Crea un beneficio |
| `PATCH` | `/api/beneficios/:id` | `admin` | Actualiza un beneficio |
| `DELETE` | `/api/beneficios/:id` | `admin` | Elimina un beneficio |
| `GET` | `/api/agrupaciones` | `admin`, `docente` | Lista agrupaciones musicales |
| `GET` | `/api/agrupaciones/:id` | `admin`, `docente` | Obtiene una agrupación por ID |
| `GET` | `/api/agrupaciones/:id/integrantes` | `admin`, `docente` | Lista los integrantes vinculados a través de `matriculas_agrupaciones` |
| `POST` | `/api/agrupaciones` | `admin` | Crea una agrupación |
| `PATCH` | `/api/agrupaciones/:id` | `admin` | Actualiza una agrupación |
| `DELETE` | `/api/agrupaciones/:id` | `admin` | Elimina una agrupación |

### Carga de Datos (`/api/carga-datos`)

| Método | Ruta | Roles permitidos | Descripción / Reglas |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/carga-datos/alumnos` | `admin` | Deshabilitado temporalmente: responde `503 Service unavailable` |

---

## 8. Validaciones, Convenciones y Estado Actual

### Validaciones y Convenciones

* **RUT chileno (`backend/src/validations/rut.helper.js`):** se valida el dígito verificador mediante el algoritmo Módulo 11 (`0`-`9` o `K`) y se normaliza eliminando puntos y espacios antes de persistir, guardándose con formato `XXXXXXXX-X` (máximo 12 caracteres).
* **Teléfonos y obligatoriedad:** los espacios en números telefónicos se limpian antes de guardar; los esquemas Joi, los modelos TypeORM y los formularios HTML mantienen consistencia de campos obligatorios (`nullable: false`), incluyendo `personas.apellido_materno` y `docentes.especialidad`.
* **Interfaz y accesibilidad:** las convenciones visuales, tokens de color para modo claro y oscuro, tipografía, foco de teclado y diseño responsivo se especifican en [DESIGN.md](DESIGN.md).

### Estado Actual y Pendientes Técnicos

1. **Carga de datos desde Excel deshabilitada:** la ruta `POST /api/carga-datos/alumnos` responde `503` y el acceso correspondiente en `frontend/js/alumnos.js` se encuentra oculto
2. **Eliminación de `seedDatabase()`:** actualmente `createAdmin()` invoca `seedDatabase()` en `backend/src/config/initialSetup.js` cuando la tabla `docentes` está vacía. Esta función será eliminada cuando este listo el MVP
3. **Migraciones versionadas:** el esquema se gestiona hoy mediante `synchronize` de TypeORM (`DB_SYNC`). Se utilizarán migraciones explícitas de TypeORM para cambios de esquema futuros en producción.
