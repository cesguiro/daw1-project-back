# Plan del back — daw1-project (librería «Entre páginas»)

Documento de trabajo para implementar el back de Spring Boot que sustituya a la API
simulada del front. Autocontenido: se puede entregar a una sesión nueva sin más contexto.

Fecha: 2026-11-30
Repositorios (carpetas hermanas dentro del proyecto):

- Front: `front/`
- Back: `back/`
- Despliegue: `deploy/`

Las rutas de los repositorios citadas en este documento se refieren a esa carpeta común.

## 1. Contexto

El front es una aplicación de librería en TypeScript + HTML que hoy consume una API
simulada (`front/scripts/servidor-api.cjs`, JSON Server + `json-server-auth`). El back es
solo el esqueleto de Spring Boot.

Documentos y referencias que mandan:

- `front/docs/contrato-api.md`: contrato de la API (fuente principal).
- `front/scripts/servidor-api.cjs`: implementación de referencia ejecutable. Sus tests en
  `front/tests/*.test.cjs` son el checklist de comportamiento.
- `front/src/api.ts`: llamadas reales del front.
- `deploy/compose.yaml` y `front/nginx.conf`: despliegue.

Estado del back:

- Spring Boot **4.2.0**, Java 25.
- Starters: `webmvc`, `jdbc`, `flyway`, `flyway-mysql`, driver MariaDB.
- Configuración S3/MinIO presente pero **sin uso** por el front (portadas externas).
- No hay dominio, seguridad ni validación todavía.
- `spring.datasource.url` por defecto `jdbc:mariadb://localhost:3306/miapp`.

## 2. Decisiones cerradas

1. **Persistencia**: JDBC puro con `JdbcClient` y SQL explícito. Sin JPA/Hibernate.
2. **Autenticación**: tokens **opacos** (no JWT) con par access/refresh, rotación y
   detección de reuso. Filtro propio `OncePerRequestFilter`. **Sin Spring Security**;
   solo `spring-security-crypto` para BCrypt.
3. **Códigos de error**: se sigue el contrato → `401` credenciales incorrectas, `409`
   correo duplicado. El front se adaptará (tareas F01).
4. **Publicación de reseñas** (`POST /api/books/{id}/reviews`): fuera de alcance. El
   formulario del front está deshabilitado.
5. **Logout** real en servidor: `POST /api/logout`.
6. **IDs**: libros string (`b01`), usuarios numéricos, pedidos UUID string, reseñas string.
7. **Puerto**: en producción 8080 tras nginx; en desarrollo 3000 para no chocar con el
   servidor web del front (8080). Ruta `/api` conservada por nginx.

Referencia del patrón de tokens: <https://cesguiro.es/doku.php/clase/daw/prog/login>

## 3. Autenticación opaca (diseño)

### Generación y almacenamiento

- `SecureRandom` 32 bytes → Base64 URL sin padding (43 caracteres).
- En BD solo el SHA-256 hexadecimal del token. Nunca el valor en claro, nunca en logs.
- No hace falta sal: el token ya tiene 256 bits de entropía.
- Contraseñas con BCrypt (`BCryptPasswordEncoder`). El hash del seed
  `$2a$10$pzeSrW5TRJpamGIOXZcAtOCh24EuNw/wGttIL/oM9.LdFI7jg9e/C` corresponde a
  `alumno@ejemplo.test` / `clave123` y debe seguir funcionando.

### Duraciones

- Access: 1 h (mantiene la expectativa actual del front y del contrato).
- Refresh: 7 días.
- Configurables por propiedades (`ACCESS_TTL`, `REFRESH_TTL`).
- Al rotar, el access anterior se deja caducar (evita 401 en peticiones en vuelo). La
  unidad de revocación es la **sesión**.

### Filtro y contexto

- `AccessTokenFilter extends OncePerRequestFilter`:
  - CORS/preflight `OPTIONS` pasa sin autenticar.
  - Extrae `Authorization: Bearer <token>`, hashea, busca `ACCESS` no caducado y con
    sesión no revocada.
  - Si es válido, guarda `AuthenticatedPrincipal(userId)` en `SecurityContext`.
  - `SecurityContext` usa `ThreadLocal` y se limpia en `finally`.
  - Token inválido en ruta pública: se ignora.
- Rutas protegidas: el controlador empieza con `SecurityContext.requireUserId()`, que
  lanza `AuthenticationRequiredException` → 401 con el JSON de error.
- `/api/session` responde 200 `{active:true}` si hay principal; 401 si no.

### Rotación y reuso

- `POST /api/refresh` con `{refreshToken}`:
  - Transacción con `SELECT ... FOR UPDATE` sobre la fila del refresh.
  - Si no está consumido y no ha caducado: marcar `consumed_at`, crear nuevo par en la
    misma sesión y devolverlo.
  - Si ya estaba consumido: **revocar la sesión completa** y 401.
  - Si pertenece a sesión revocada o ha caducado: 401.
  - Un access token en `/refresh` o un refresh como Bearer → 401.
- Dos refresh simultáneos: uno gana; el otro detecta reuso y revoca. El cliente debe
  hacer single-flight y no reintentar a ciegas tras un error de red ambiguo.
- `POST /api/logout` con `{refreshToken}`: revoca la sesión y responde **204 siempre**
  (idempotente, no revela si existía). No depende del access para funcionar con access
  caducado.
- Limpieza opcional programada de tokens caducados/revocados antiguos.

## 4. Esquema de base de datos (Flyway)

`V1__esquema.sql`:

```text
users(id BIGINT PK AI, name VARCHAR(100), email VARCHAR(255) UNIQUE,
      password_hash VARCHAR(100), created_at DATETIME(3))

books(id VARCHAR(20) PK, title, author, category, cover_url, price_cents INT,
      discount_percent TINYINT, description TEXT, active BOOLEAN DEFAULT TRUE)
-- catálogo filtra active = 1; el carrito hace LEFT JOIN con active = 1 para devolver book null

reviews(id VARCHAR(36) PK, book_id FK books, user_id FK users NULL,
        user_name VARCHAR(100), rating TINYINT, comment TEXT, created_at,
        UNIQUE(book_id, user_id))  -- seed con user_id NULL

cart_items(id BIGINT PK AI, user_id FK, book_id FK, quantity TINYINT,
           UNIQUE(user_id, book_id))  -- el id AI conserva el orden de inserción

cart_merges(merge_id VARCHAR(100) PK, user_id FK, fingerprint CHAR(64), created_at)

orders(id CHAR(36) PK, user_id FK, request_id VARCHAR(100), request_fingerprint,
       created_at DATETIME(3), item_count INT, total_cents INT,
       UNIQUE(user_id, request_id))

order_items(order_id FK orders, book_id VARCHAR(20), title, author, cover_url,
            quantity TINYINT, unit_price_cents INT, subtotal_cents INT,
            PRIMARY KEY(order_id, book_id))  -- snapshot, sin FK a books

auth_sessions(id CHAR(36) PK, user_id FK, created_at, revoked_at NULL)

auth_tokens(id BIGINT PK AI, session_id FK auth_sessions, token_hash CHAR(64) UNIQUE,
            kind ENUM('ACCESS','REFRESH'), expires_at DATETIME(3),
            consumed_at DATETIME(3) NULL, created_at DATETIME(3))
```

Índices: `auth_tokens(token_hash)` único, `auth_tokens(session_id)`,
`auth_tokens(expires_at)`, `cart_items(user_id)`, `orders(user_id)`,
`reviews(book_id)`, `cart_merges(user_id)`.

`V2__datos_iniciales.sql`: importar de `front/data/db.json` los 24 libros, 10 reseñas y
el usuario demo. Los precios finales y las medias del seed cuadran exactamente con el
contrato; no guardar valores derivados en BD.

## 5. Reglas de negocio y contrato

### Convenciones

- JSON `application/json`; rutas con prefijo `/api`.
- Importes en céntimos enteros. Descuento entero 0..100.
- Fechas ISO 8601 con `Z` (guardar UTC).
- Error estándar:

```json
{ "error": { "code": "CODIGO", "message": "Texto" } }
```

Códigos: `VALIDATION_ERROR`, `UNAUTHORIZED`, `NOT_FOUND`, `CONFLICT`,
`CART_CHANGED`, `REQUEST_CONFLICT`, `INVALID_CARD`, `CARD_DECLINED`,
`ACCOUNT_NOT_FOUND`, `INTERNAL_ERROR`. Estados 400, 401, 402, 404, 409, 500.

- Precio final: `Math.round(priceCents * (100 - discountPercent) / 100.0)`.
- Media: `ROUND(AVG(rating), 1)`; sin reseñas → `null` y `reviewCount: 0`.
- No fallar por campos JSON desconocidos (mantener el default de Spring).
- Desactivar la coerción de decimales a enteros (`accept-float-as-int=false`).

### Endpoints

| Método y ruta | Auth | Formato |
|---|---|---|
| `POST /api/register` | no | `{name,email,password}` → 201 `{accessToken,refreshToken,user}`; 409 duplicado |
| `POST /api/login` | no | `{email,password}` → 200 igual; 401 credenciales |
| `POST /api/refresh` | no | `{refreshToken}` → 200 par; 401 |
| `POST /api/logout` | no | `{refreshToken}` → 204 siempre |
| `GET /api/session` | Bearer | 200 `{active:true}` / 401 |
| `GET /api/books?page&size` | no | página 1-based, default 1/6, size 1..100 |
| `GET /api/books/{bookId}` | no | detalle con `description`; 404 |
| `GET /api/books/{bookId}/reviews?page&size` | no | default 1/5, size ≤ 100; 404 si no existe el libro |
| `GET /api/cart` | Bearer | `{items:[{bookId,quantity,book}]}` |
| `POST /api/cart/items` | Bearer | `{bookId,quantity}` suma; devuelve carrito |
| `PATCH /api/cart/items/{bookId}` | Bearer | `{quantity}` sustituye |
| `DELETE /api/cart/items/{bookId}` | Bearer | elimina; devuelve carrito |
| `POST /api/cart/merge` | Bearer | `{mergeId,items:[{bookId,quantity}]}` idempotente |
| `POST /api/orders` | Bearer | `{requestId,items:[{bookId,quantity,expectedPriceCents}],payment}` |
| `GET /api/orders` | Bearer | array resumen desc |
| `GET /api/orders/{orderId}` | Bearer | detalle; 404 si es de otro usuario |
| `GET /api/orders/by-request/{requestId}` | Bearer | pedido del usuario o 404 |

### Catálogo y reseñas

- Orden por `id` ascendente.
- `page` y `size` deben ser enteros positivos; `size` ≤ 100 → si no, 400.
- Página fuera de rango → `content: []`. Sin libros → `totalPages: 0`.
- Reseña: `{id,bookId,userName,rating,comment,createdAt}`. Incluir `bookId` es inocuo y
  compatible con `front/src/libros.ts`.
- Reseñas ordenadas por `created_at DESC`, `id ASC`.

### Carrito

- Identidad **solo** del token; ignorar `userId` del body.
- `POST /items`: validar cantidad 1..99 → 400; libro inexistente → 404; si ya existe
  sumar y, si supera 99, 400 sin modificar; si no existe, crear.
- `PATCH`: cantidad 1..99 → 400; línea inexistente → 404.
- `DELETE`: línea inexistente → 404.
- Todas devuelven el carrito completo, con líneas en orden de inserción.
- `book` es el libro actual o `null` si ya no está activo/existe.
- Operaciones concurrentes seguras (upsert/`SELECT ... FOR UPDATE`).
- Límite de 100 libros distintos: decidir e implementar de forma coherente con el front.

### Combinación de invitado

- Validar `mergeId` `[A-Za-z0-9-]{1,100}`, `items` 1..100, sin `bookId` duplicados,
  cantidades 1..99 → 400.
- Validar **todo** antes de escribir: libro inexistente → 404; suma > 99 → 400; sin
  cambios parciales.
- Huella canónica: JSON ordenado por `bookId` + SHA-256.
- Reintento mismo usuario + huella → 200 con carrito actual sin sumar.
- Mismo `mergeId` con otro usuario o contenido → 409 `CONFLICT`.
- `merge_id` único en BD; resolver la carrera releyendo.

### Pedidos

Orden de validaciones (el front depende de los códigos):

1. Forma: `requestId` `[A-Za-z0-9-]{1,100}`, 1..100 líneas, `bookId` únicos, cantidad
   1..99, `expectedPriceCents` entero ≥ 0 → 400 `VALIDATION_ERROR`.
2. Idempotencia por usuario: mismo `requestId` y mismas líneas (huella canónica) → **200**
   con el pedido original; líneas distintas → 409 `REQUEST_CONFLICT`.
3. Carrito actual: mismas líneas y cantidades → si no, 409 `CART_CHANGED`.
4. Libro y precio: si no existe o `expectedPriceCents` no coincide con el precio final
   actual → 409 `CART_CHANGED`.
5. Pago ficticio:
   - `name` 1..100 no vacío, `number` 16 dígitos, `expiry` `MM/AA` no caducada,
     `cvv` 3 dígitos. Incorrecto → 400 `INVALID_CARD`.
   - `4242424242424242` acepta.
   - `4000000000000002` → 402 `CARD_DECLINED`.
   - `4000000000009995` → 402 `ACCOUNT_NOT_FOUND`.
   - Cualquier otro → 400 `INVALID_CARD`.
6. Crear pedido + snapshot de líneas + vaciar carrito en **una transacción**; 201 con el
   detalle completo.

Reglas adicionales:

- Totales calculados en servidor; `expectedPriceCents` solo detecta cambios.
- Snapshot: título, autor, portada y `unitPriceCents` aplicados al comprar.
- `itemCount` = suma de cantidades; `totalCents` = suma de subtotales.
- Nunca persistir ni devolver tarjeta, `requestId`, huella ni `userId`.
- `GET /api/orders`: solo del usuario, más recientes primero, con
  `{id,createdAt,itemCount,totalCents}`.
- `GET /api/orders/{id}` y `/by-request/{requestId}`: 404 si no es del usuario.
- Reintento de un pedido aceptado devuelve 200 y **no vacía un carrito posterior**.

## 6. Tareas

### M1 — Base y autenticación

| ID | Tarea | Criterio |
|---|---|---|
| T01 | Añadir `spring-boot-starter-validation`, `spring-security-crypto`, Testcontainers MariaDB. No jjwt ni security starter | `./mvnw verify` |
| T02 | Config: `SERVER_PORT`, `ACCESS_TTL`, `REFRESH_TTL`, CORS dev, UTC, ISO-8601, `accept-float-as-int=false`, timezone del driver | Arranca en 3000 en dev |
| T03 | Paquetes `config`, `security`, `controller`, `service`, `repository`, `dto`, `error` | Estructura clara |
| T04 | `ApiException`, `ErrorCode`, `@RestControllerAdvice` | Formato de error y estados correctos |
| T05 | `TokenService` (generar/hashear/buscar), `AuthService` (login/refresh/revoke), `SecurityContext`, `AuthenticatedPrincipal`, `AccessTokenFilter` | Tests de auth |
| T06 | CORS y preflight `OPTIONS` sin autenticar | Front 8080 → back 3000 |
| T07 | `V1__esquema.sql` completo | `flyway:info` limpio |
| T08 | `V2__datos_iniciales.sql` desde `db.json` | Catálogo idéntico |
| T09 | `Prices` y `Fingerprints` | Tests unitarios |
| T10 | Registro, login, refresh, logout, session | Matriz de auth |
| T11 | Aislamiento y tipos de token | Refresh como Bearer → 401; token de otro usuario no accede |

### M2 — Catálogo (público)

| ID | Tarea |
|---|---|
| T12 | Paginación común y validación |
| T13 | `GET /books` y `GET /books/{id}` |
| T14 | `GET /books/{id}/reviews` |
| T15 | Tests de contrato del catálogo |

### M3 — Carrito

| ID | Tarea |
|---|---|
| T16 | `GET /cart` con libro actual o `null`, orden de inserción |
| T17 | `POST /items` |
| T18 | `PATCH` y `DELETE` |
| T19 | Concurrencia y tests de `front/tests/carrito.test.cjs` |

### M4 — Combinación

| ID | Tarea |
|---|---|
| T20 | Validación completa sin escrituras parciales |
| T21 | Idempotencia por `mergeId` y concurrencia |
| T22 | Tests de combinación |

### M5 — Pedidos

| ID | Tarea |
|---|---|
| T23 | Tablas y repositorio |
| T24 | Validación e idempotencia |
| T25 | Comparación con carrito y precios |
| T26 | Pago ficticio |
| T27 | Transacción de creación y vaciado |
| T28 | Listado, detalle y by-request |
| T29 | Tests de `front/tests/pedidos.test.cjs` |

### M6 — Entrega

| ID | Tarea |
|---|---|
| T30 | Suite MockMvc + Testcontainers espejo de `front/tests` |
| T31 | Revisión de seguridad y logs |
| T32 | README del back, variables, `curl`, verificación nginx/Flyway |
| T33 | Decidir S3/MinIO (documentar como no usado) |

Orden: `M1 → M2 → M3 → M4 → M5 → M6`. M2 puede ir en paralelo con M1 tras T07/T08.

## 7. Tareas de coordinación en el front (otro repo)

| ID | Tarea |
|---|---|
| F01 | `login.ts`: 401 → credenciales incorrectas. `registro.ts`: 409 → correo duplicado |
| F02 | `sesion.ts`: guardar/leer/borrar `accessToken` y `refreshToken` |
| F03 | `api.ts`: wrapper `fetch` autenticado, `refrescar()`, single-flight con Web Locks, reintento único tras 401 (seguro: el 401 ocurre antes del controlador) |
| F04 | `cabecera.ts`: logout llama a `POST /api/logout` y limpia local siempre |
| F05 | `docs/contrato-api.md` y README: refresh/logout y comportamiento de caducidad |
| F06 | Tests del front: renovación, reuso y logout |

## 8. Casos de prueba imprescindibles

Autenticación:

- Login correcto devuelve par; en BD solo hashes; el token en claro no aparece.
- Credenciales incorrectas → 401 sin crear tokens.
- Access caducado → 401; sesión revocada → 401; refresh como Bearer → 401.
- Refresh válido rota el par; reutilizar el anterior → 401 y revoca la sesión completa.
- Dos refresh simultáneos → uno 200 y el otro 401 con sesión revocada.
- Logout con refresh → 204; después el access devuelve 401.
- Registro duplicado → 409; la respuesta no incluye hash.

Catálogo:

- `b01` → `finalPriceCents=1196`, `averageRating=4.3`, `reviewCount=6`.
- `size=0`, `size=101`, `page=0`, no entero → 400.
- Página fuera de rango → `content: []`, `totalPages` correcto.
- Libro inexistente → 404 en detalle y reseñas.

Carrito:

- Sin token → 401; línea de otro usuario no visible.
- Sumar hasta 99; el siguiente intento → 400 y no modifica.
- `PATCH`/`DELETE` de línea inexistente → 404.
- Orden de líneas estable por inserción.
- Libro desactivado → `book: null`.

Combinación:

- Casos de `carrito.test.cjs` líneas 52-63 (orden `[b01,b04]`, reintento sin sumar,
  409 con otro usuario/contenido, 99+1 → 400, duplicados → 400, inexistente → 404).

Pedidos:

- `front/tests/pedidos.test.cjs` completo.
- 402 con los dos números de rechazo; 400 con tarjeta inválida/caducada.
- `CART_CHANGED` por cantidad o precio distinto, sin vaciar carrito.
- `REQUEST_CONFLICT` con el mismo `requestId` y líneas distintas.
- Reintento aceptado → 200 con el mismo id y carrito posterior intacto.
- Pedido de otro usuario → 404 en detalle y by-request.
- Ningún dato de tarjeta en BD ni en la respuesta; `payment`, `requestId` y `userId`
  no aparecen en el JSON.

## 9. Notas de implementación

- Fechas: guardar UTC; leer como `Instant`; `connectionTimeZone=UTC`.
- MariaDB 12.3 en Compose; local puede usarse un contenedor equivalente.
- `orders`: orden determinista por `created_at DESC` y desempate estable.
- `order_items` sin FK a `books` para conservar el snapshot.
- `books.active` permite devolver `book: null` en el carrito sin romper FKs.
- No registrar contraseñas, tokens ni tarjetas. No devolver stack traces.
- En despliegue, nginx hace `proxy_pass http://app:8080` conservando `/api`; los
  controladores deben mapear `/api/...`.
- En desarrollo, arrancar el back en 3000 y permitir CORS desde `http://localhost:8080`.

## 10. Definición de hecho

- El front actual funciona contra el back sin tocar `js/` ni el contrato, salvo F01-F06.
- Los casos de prueba de la sección 8 pasan en integración con MariaDB real.
- Flyway crea y siembra la BD desde cero sin pasos manuales.
- No hay JWT ni dependencias de Spring Security.
- Los tokens se almacenan hasheados y se pueden revocar.
- `./mvnw verify` y el arranque en limpio funcionan.
