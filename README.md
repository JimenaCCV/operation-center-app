# Centro de Operaciones AI

Backend (Node.js + Express + TypeScript + MongoDB/Mongoose) para organizar actividades escolares: cada actividad tiene pasos con tiempo estimado, y la API arma un plan de sesión según los minutos que tengas disponibles.

Proyecto integrador del curso *Tecnologías de desarrollo en el servidor* (ITESO). Este repositorio contiene el Entregable 1 (features 1–3), el Entregable 2 (features 4–6) y el **cierre técnico del Entregable 4**: pruebas migradas a Jest, la feature 4 probada con casos de happy path, error y borde, defectos corregidos y evidencia en [`evidencia/`](evidencia/). Incluye un front web sencillo en [`web/`](web/README.md).

## Problema y usuarios

Estudiantes con varias entregas a la vez suelen saber *qué* tienen pendiente, pero no *por dónde empezar* ni *cuánto cabe* en el tiempo que tienen hoy. La API guarda las actividades de cada persona con sus pasos, calcula su urgencia por fecha de entrega y propone qué hacer en una sesión de N minutos.

- **Usuario**: estudiante registrado; solo ve y modifica sus propias actividades.
- **Administrador**: puede consultar la lista de usuarios (base para auditoría en entregas posteriores).

## Features

| # | Entrega | Feature | Qué hace |
|---|---------|---------|----------|
| 1 | 1 | Autenticación y roles | Registro, login con JWT, ruta protegida por rol (`admin`). |
| 2 | 1 | Actividades con pasos | Crear una actividad con pasos, consultarla y marcar pasos como hechos (el estado se deriva solo). |
| 3 | 1 | Listar y planear pendientes | Listar con filtros (materia, estado, urgencia) y paginación; plan de sesión para N minutos. |
| 4 | 2 | Edición y borrado | Editar los datos de una actividad, cerrarla a mano (entregada o cancelada), borrarla; agregar, editar y quitar pasos. Una actividad cerrada ya no se modifica. |
| 5 | 2 | Resumen de carga | Cuántas actividades hay por estado y urgencia, pasos y minutos pendientes, y la próxima entrega. |
| 6 | 2 | Límite de intentos | Login y registro bloquean por IP tras demasiados intentos (429 con `Retry-After`). En login solo cuentan los fallidos. |

## Requisitos

- Node.js 20 o superior
- MongoDB 6/7 corriendo (local con Docker, o un cluster de MongoDB Atlas)

## Instalación y ejecución

```bash
# 1. Dependencias
npm install

# 2. Variables de entorno (copia el ejemplo y cambia JWT_SECRET)
cp .env.example .env

# 3. Base de datos local (opcional si usas Atlas)
docker compose up -d

# 4. Servidor en modo desarrollo -> http://localhost:3000/api
npm run dev
```

Comprueba que responde:

```bash
curl http://localhost:3000/api/health
# {"status":"ok"}
```

Con el servidor corriendo, en otra terminal puedes recorrer las features con requests reales:

```bash
npm run demo     # Entregable 1: features 1–3

# Entregable 2: features 4–6. Arranca el servidor con un límite bajo para que el bloque del 429 no tarde:
#   RATE_LIMIT_MAX=5 npm run dev
npm run demo2
```

La salida de referencia de los dos scripts está en [`evidencia/final-demo-salida.txt`](evidencia/final-demo-salida.txt) (Entregable 4) y [`evidencia/demo2-salida.txt`](evidencia/demo2-salida.txt) (Entregable 2).

Para el video hay un recorrido con pausas entre pasos: `bash scripts/demo-video.sh` (ver [`evidencia/GUION-VIDEO.md`](evidencia/GUION-VIDEO.md)).

### Variables de entorno

| Variable | Descripción | Por defecto |
|----------|-------------|-------------|
| `PORT` | Puerto HTTP | `3000` |
| `MONGODB_URI` | Cadena de conexión a MongoDB | `mongodb://127.0.0.1:27017/op-jccv` |
| `JWT_SECRET` | Secreto para firmar tokens (≥ 16 caracteres) | *(obligatoria)* |
| `JWT_EXPIRES_IN` | Vigencia del token | `1h` |
| `BCRYPT_ROUNDS` | Costo de bcrypt | `10` |
| `RATE_LIMIT_MAX` | Intentos permitidos por IP y ventana en login (solo fallidos) y registro | `10` |
| `RATE_LIMIT_WINDOW_MIN` | Duración de la ventana del límite, en minutos | `15` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_NAME` | Solo para `npm run seed` | — |

Con `NODE_ENV=test` (las pruebas) el límite de intentos de la app está desactivado.

### Scripts

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Servidor con recarga (tsx watch) |
| `npm run build` / `npm start` | Compila a `dist/` y ejecuta |
| `npm test` | Pruebas con Jest (`--runInBand`). Las de API necesitan MongoDB; usan la base `op-jccv-test` o `MONGODB_TEST_URI` |
| `npm run test:verbose` | Igual, con el nombre de cada prueba |
| `npm run test:coverage` | Pruebas con cobertura de las reglas puras (`src/domain`) |
| `npm run typecheck` | Verifica tipos sin compilar |
| `npm run seed` | Crea un administrador con `ADMIN_EMAIL` / `ADMIN_PASSWORD` |
| `npm run demo` | Recorre las features 1–3 con `curl` |
| `npm run demo2` | Recorre las features 4–6 con `curl` (servidor con `RATE_LIMIT_MAX=5`) |

## Estructura

```text
src/
  app.ts, server.ts       Express (createApp) y arranque
  config/                 env (validación con zod) y conexión a MongoDB
  routes/                 Qué URL y método -> qué controlador y middlewares
  controllers/            Traducen HTTP <-> servicios (sin lógica de negocio)
  services/               Casos de uso: autenticar, crear, editar, borrar, listar, planear, resumir
  models/                 Esquemas Mongoose (User, Activity con pasos embebidos)
  domain/
    status.ts             Estados, cierre (checkClose), edición de pasos (statusAfterStepEdit), máximo de pasos
    urgency.ts            Urgencia por fecha de entrega
    planner.ts            Planificador de sesión
    summary.ts            Resumen de carga (summarize)
  middleware/
    auth.middleware.ts    authenticate, requireRole
    validate.middleware.ts  Validación de body y query con zod
    rate-limit.middleware.ts  Límite de intentos (createAuthLimiter, express-rate-limit)
    error.middleware.ts   Respuesta de error uniforme
  validators/             Esquemas zod de body y query
  scripts/seed.ts         Crea un administrador
tests/
  domain/                 Pruebas de reglas puras (sin base de datos)
  api/                    Pruebas de endpoints con supertest
  middleware/             Límite de intentos y errores globales (sin base de datos)
  setup-env.ts            Variables de entorno de prueba (Jest las carga antes de cada archivo)
jest.config.js            Configuración de Jest (ts-jest)
scripts/demo.sh           Demostración con curl (Entregable 1)
scripts/demo2.sh          Demostración con curl (Entregable 2)
scripts/demo-video.sh     Recorrido con pausas para grabar el video (Entregable 4)
evidencia/                Salidas de pruebas y demos, tabla de casos y guiones (Entregables 2 y 4)
web/                      Front web (React + Vite), ver web/README.md
```

Flujo de una petición: `Route -> middleware (authenticate / validate) -> Controller -> Service -> Model -> MongoDB`. Los errores llegan a un único middleware que responde `{ "error": { "message", "details?" } }`.

## API

Todas las rutas cuelgan de `/api`. Las marcadas con 🔒 requieren `Authorization: Bearer <token>`.

15 endpoints: 10 del Entregable 1, 5 nuevos del Entregable 2 (★) y 1 ampliado (☆).

| Método | Endpoint | Propósito | HTTP |
|--------|----------|-----------|------|
| GET | `/api/health` | Comprobar que el servidor responde | 200 |
| POST | `/api/auth/register` | Crear cuenta (con límite de intentos) | 201, 400, 409, 429 |
| POST | `/api/auth/login` | Iniciar sesión y recibir JWT (con límite de intentos fallidos) | 200, 400, 401, 429 |
| GET | `/api/auth/me` 🔒 | Datos de la cuenta autenticada | 200, 401 |
| GET | `/api/users` 🔒 admin | Listar usuarios | 200, 401, 403 |
| POST | `/api/activities` 🔒 | Crear actividad con pasos | 201, 400, 401 |
| GET | `/api/activities/:id` 🔒 | Consultar una actividad propia | 200, 401, 404 |
| PATCH ★ | `/api/activities/:id` 🔒 | Editar `title`, `course`, `brief`, `dueAt` (`null` los quita) o cerrar con `status: "entregada" \| "cancelada"` | 200, 400, 401, 404, 409 |
| DELETE ★ | `/api/activities/:id` 🔒 | Borrar una actividad (en cualquier estado) | 204, 401, 404 |
| POST ★ | `/api/activities/:id/steps` 🔒 | Agregar un paso `{ text, estimateMin? }` | 201, 400, 401, 404, 409 |
| PATCH ☆ | `/api/activities/:id/steps/:stepId` 🔒 | Marcar/desmarcar (`done`) y, ahora también, editar `text` y `estimateMin` | 200, 400, 401, 404, 409 |
| DELETE ★ | `/api/activities/:id/steps/:stepId` 🔒 | Quitar un paso | 200, 401, 404, 409 |
| GET | `/api/activities` 🔒 | Listar con filtros `course`, `status`, `urgency`, `limit`, `offset` | 200, 400, 401 |
| GET | `/api/plan?minutes=N` 🔒 | Plan de sesión para N minutos (con `overBudget` y `overMin` si el primer paso no cabe) | 200, 400, 401 |
| GET ★ | `/api/summary` 🔒 | Resumen de carga del usuario | 200, 401 |

Una actividad ajena, inexistente o con id mal formado siempre responde 404. Un body vacío o solo con campos desconocidos en los PATCH responde 400. `dueAt` acepta texto ISO 8601 o número; `true`, `false` o un arreglo responden 400. **Contrato de `null`:** al crear (`POST`), «sin fecha» se expresa omitiendo `dueAt`, y `dueAt: null` es una entrada inválida (400, nunca se guarda como 1970-01-01). En el `PATCH`, `null` significa «quitar la fecha». Así ninguna actividad queda vencida por una fecha que nadie pidió.

Errores comunes a todas las rutas: JSON mal formado → 400, body de más de 100 kb → 413, charset o `Content-Encoding` no soportado → 415, ruta o método inexistente → 404, error interno → 500 con mensaje genérico (sin stack). Siempre en el formato `{ "error": { "message", "details?" } }`.

### Ejemplo: entregar con pasos pendientes

```bash
curl -X PATCH "http://localhost:3000/api/activities/$ID" -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"status":"entregada"}'
# HTTP 409
# { "error": { "message": "Faltan 3 paso(s) por completar" } }
```

### Ejemplo: resumen de carga

```bash
curl 'http://localhost:3000/api/summary' -H "Authorization: Bearer $TOKEN"
```

```json
{
  "total": 2,
  "open": 1,
  "byStatus": { "pendiente": 1, "en_curso": 0, "lista": 0, "entregada": 1, "cancelada": 0 },
  "byUrgency": { "vencida": 0, "critica": 0, "pronto": 1, "holgada": 0, "sin_fecha": 0 },
  "pendingSteps": 2,
  "remainingMin": 45,
  "nextDue": { "id": "6af250ca3ecf46ebde7b36c7", "title": "Lectura de Bioética", "dueAt": "2026-11-11T23:01:30.821Z", "urgency": "pronto" }
}
```

### Ejemplo: plan de 25 minutos

```bash
curl 'http://localhost:3000/api/plan?minutes=25' -H "Authorization: Bearer $TOKEN"
```

```json
{
  "minutes": 25,
  "steps": [
    {
      "activityId": "6ad174ef2d7495e7f9e7fb26",
      "activityTitle": "Entregable 1",
      "stepId": "6ad174ef2d7495e7f9e7fb28",
      "text": "Escribir README",
      "estimateMin": 20,
      "startsAtMin": 0
    }
  ],
  "totalMin": 20,
  "remaining": 1,
  "overBudget": false,
  "overMin": 0
}
```

**Política de sobretiempo.** Si el primer paso por sí solo no cabe en los minutos pedidos, la API lo propone igual como paso de arranque, pero marca la sesión con `overBudget: true` y `overMin` (los minutos de más). Por ejemplo, con 10 minutos y un paso de 90 responde `totalMin: 90`, `overBudget: true` y `overMin: 80`. Ningún otro paso se agrega si excede el tiempo, así que el sobretiempo solo puede venir de ese primer paso. El front lo avisa en color de advertencia («Este paso dura 1 h 30 min y excede tus 10 min por 1 h 20 min. Tómalo como arranque o divídelo en pasos más cortos.») y no lo presenta como si cupiera.

## Reglas de dominio

- **Urgencia** (por fecha de entrega): `vencida` (ya pasó), `critica` (< 24 h), `pronto` (< 72 h), `holgada`, `sin_fecha`.
- **Estado** (se deriva de los pasos): todos hechos -> `lista`; algunos -> `en_curso`. Una actividad `entregada` o `cancelada` nunca se reabre.
- **Plan de sesión**: ordena por fecha de entrega (sin fecha, al final), respeta el orden de los pasos de cada actividad y llena el tiempo con pasos de otras actividades cuando el siguiente no cabe. Siempre incluye al menos un paso; si ese primer paso excede el tiempo, la sesión se marca con `overBudget` y `overMin` (ver «Política de sobretiempo»).

Entregable 2 (`src/domain/status.ts` y `src/domain/summary.ts`, funciones puras probadas con Jest):

- **Actividad cerrada** (`entregada` o `cancelada`): no se editan sus datos ni se agregan, editan o quitan pasos (409 «La actividad está cerrada y no se puede modificar»). Sí se puede marcar o desmarcar un paso y borrar la actividad entera.
- **Cerrar a mano** (`checkClose`): `cancelada` siempre que esté abierta; `entregada` solo si no quedan pasos pendientes (o no tiene pasos). Si no, 409 «Faltan N paso(s) por completar».
- **Estado al agregar o quitar pasos** (`statusAfterStepEdit`): sin pasos vuelve a `pendiente`; si no, se deriva de los pasos (agregar un paso a una actividad `lista` la regresa a `en_curso`; si los que quedan están todos hechos, pasa a `lista`).
- **Máximo 50 pasos** por actividad: el 51.º responde 409.
- **Resumen** (`summarize`): `byStatus` cuenta todas las actividades; `byUrgency`, `pendingSteps` y `remainingMin`, solo las abiertas. `nextDue` es la abierta con la fecha futura más cercana; las vencidas y las que no tienen fecha no cuentan.

## Pruebas (Jest)

```bash
docker compose up -d        # MongoDB para las pruebas de API (o define MONGODB_TEST_URI)
npm test                    # 11 suites, 122 pruebas
npm run test:verbose        # con el nombre de cada prueba
npm run test:coverage       # cobertura de src/domain
```

- **Herramientas:** Jest 29 con ts-jest, supertest para las rutas y una base MongoDB de prueba (`op-jccv-test`) que se vacía al inicio y al final de cada archivo. Los archivos corren en serie (`--runInBand`) porque comparten esa base.
- **Feature seleccionada para testing:** Feature 4, *edición, cierre y borrado de actividades y pasos*. Tiene 48 casos con ID: 10 de happy path (HP), 19 de error (ER) y 19 de borde (ED). Están en `tests/domain/status-edit.test.ts` y `tests/api/edit-delete.test.ts`. La tabla completa está en [`evidencia/CASOS-F4.md`](evidencia/CASOS-F4.md).
- Para correr solo la feature: `npx jest --runInBand --verbose tests/domain/status-edit.test.ts tests/api/edit-delete.test.ts`.
- **Regresión:** antes de la migración, vitest daba 105 pruebas en 10 archivos ([`evidencia/vitest-antes.txt`](evidencia/vitest-antes.txt)). Las mismas 105 pasan en Jest ([`evidencia/jest-regresion.txt`](evidencia/jest-regresion.txt)). Después se agregaron 15: 9 de la feature 4, 1 del defecto de `dueAt` en `POST /api/activities` y 5 de errores globales. Al atender la retroalimentación del E2 se agregaron 2 más, de la política de sobretiempo del plan (`overBudget`/`overMin`): una en el dominio y una en la API. En total son 122.
- **Cobertura de `src/domain`:** 98.27 % de sentencias y 90 % de ramas ([`evidencia/jest-cobertura.txt`](evidencia/jest-cobertura.txt)).

## Demo en video

VIDEO_URL_PENDIENTE

## Seguridad

- Contraseñas con bcrypt; el hash nunca sale en las respuestas.
- JWT firmado con `JWT_SECRET`; roles `user` y `admin`. El registro público siempre crea usuarios normales.
- Cada consulta de actividades filtra por dueño: la actividad de otra persona responde 404.
- Entradas validadas con zod; `.env` está en `.gitignore`.
- Límite de intentos por IP en login (solo fallidos) y registro con `express-rate-limit`: 429 con `Retry-After`. El contador vive en memoria del proceso: se reinicia al reiniciar el servidor y no se comparte entre varias instancias.
- **Sesión en el front:** el JWT se guarda en `localStorage`. Es una decisión consciente para esta versión, porque es simple y la API no usa cookies, así que no hay riesgo de CSRF. El costo es que, si alguien lograra ejecutar un script en el origen (XSS), podría leer el token. Para reducir ese riesgo, el front no renderiza HTML crudo (no usa `dangerouslySetInnerHTML`; React escapa todo el texto) y el token expira (`JWT_EXPIRES_IN`, 1 h por defecto). La mejora prevista es una cookie `HttpOnly` + `Secure` + `SameSite` con protección CSRF.

## Limitaciones conocidas y antes de desplegar

- **Límite de intentos detrás de un proxy:** hoy la IP se toma de la conexión directa, sin `trust proxy`. Detrás de un proxy o balanceador, todos los usuarios podrían compartir la IP del proxy. Antes de desplegar hay que configurar `app.set("trust proxy", <saltos>)` con los proxies confiables, ensayar con las cabeceras reales (`X-Forwarded-For`) y, si hay más de una instancia, usar un store compartido (por ejemplo Redis) para los contadores.
- **Cambios concurrentes sobre una misma actividad:** editar datos y pasos sigue el patrón leer, modificar y `save()`. Mongoose solo envía los campos modificados, pero no hay control de versión explícito ni una prueba con dos peticiones simultáneas. El caso de riesgo es el estado derivado: si dos peticiones marcan pasos distintos al mismo tiempo, cada una recalcula `status` con la versión que leyó y el estado podría quedar desactualizado (por ejemplo `en_curso` con todos los pasos hechos) hasta la siguiente modificación. El riesgo es bajo porque solo el dueño puede modificar su actividad. La política prevista es un **rechazo controlado**: activar `optimisticConcurrency` en el esquema, responder **409** ante un conflicto de versión y que el cliente vuelva a cargar y reintente.

## Front

En [`web/`](web/README.md) hay una interfaz React + Vite + TypeScript que usa esta API: login y registro, bandeja con resumen de carga y planificador, crear, editar, cerrar y borrar actividades y sus pasos, y la lista de usuarios para administradores. Corre en el puerto 5173 y reenvía `/api` al back en el 3000.

## Origen

La lógica de dominio (`src/domain/`) está adaptada de OP-JCCV, una aplicación personal de escritorio para organizar tareas de Canvas con ayuda de Claude. Esta API toma la idea central (actividades, pasos, urgencia y planificación) y la expone como un servicio HTTP.
