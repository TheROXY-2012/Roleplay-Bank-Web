# Roleplay Bank

Banco digital completo para una economia virtual de roleplay domestico. Incluye API Node.js/TypeScript, PostgreSQL con Prisma, JWT y refresh tokens, bcrypt, WebSockets y una app web unificada para jugadores, negocios y administradores.

## Arquitectura

- `apps/api`: API REST + Socket.IO, reglas de saldo transaccionales, auditoria y seguridad.
- `apps/admin`: app web unica. En el login eliges `Jugador` o `Admin`; dentro de jugador tambien aparece `Mi negocio` si la cuenta es propietaria de uno.
- `apps/mobile`: cliente Expo opcional para Android/iOS si quieres empaquetarlo como app movil mas adelante.
- `docker-compose.yml`: PostgreSQL y API.
- `apps/api/prisma/schema.prisma`: modelo relacional completo.

## Funcionalidad

- Login con JWT y refresh token.
- Selector inicial de modo `Jugador` o `Admin` en la misma web.
- Passwords cifradas con bcrypt.
- Jugadores con saldo, codigo unico permanente, transferencias, pagos por codigo e historial filtrable.
- Directorio de negocios con menu visible para jugadores.
- Area `Mi negocio` para propietarios: catalogo, productos, carrito de cobro y solicitudes temporales por codigo.
- Administracion completa: usuarios, negocios, ajustes de saldo, auditoria, estadisticas, reinicio de economia y mercado abierto/cerrado.
- Mercado abierto/cerrado: si esta cerrado, solo el admin puede operar.
- Actualizaciones en tiempo real con WebSockets.
- Rate limiting, Helmet, CORS y logs de auditoria.

## Requisitos

- Node.js 20+
- npm 10+
- Docker Desktop o PostgreSQL 16 local

## Instalacion local

1. Copia variables:

```bash
cp .env.example .env
```

2. Cambia los secretos `JWT_ACCESS_SECRET` y `JWT_REFRESH_SECRET` por valores largos y aleatorios.

3. Levanta PostgreSQL:

```bash
docker compose up -d postgres
```

4. Instala dependencias:

```bash
npm install
```

5. Crea tablas y cliente Prisma:

```bash
npm run db:generate
npm run db:migrate
```

6. Carga datos de prueba:

```bash
npm run db:seed
```

7. Arranca API y app web en una sola terminal:

```bash
npm run dev
```

URLs locales:

- App web unificada local: `http://localhost:5173`
- API local: `http://localhost:4000`
- Produccion unificada: la API sirve tambien el panel web desde `/`
- OpenAPI JSON: `http://localhost:4000/api/openapi.json`

Cliente movil opcional:

```bash
npm run dev:mobile
```

## Usuarios seed

- Admin: `admin` / `ChangeMe123!`
- Jugador: `julen` / `Jugador123!`
- Jugador: `ana` / `Jugador123!`
- Negocio: `restaurante` / `Negocio123!`

El seed imprime los codigos unicos de los jugadores en la terminal.

## Produccion y Railway

El proyecto esta preparado para Railway con `railway.json`. Crea un proyecto en Railway, conecta este repositorio y anade una base de datos PostgreSQL. Railway usara:

- Build: `npm run build`
- Start: `npm start`
- Healthcheck: `/health`

Variables obligatorias en Railway:

`DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_DISPLAY_NAME`, `NODE_ENV=production`.

No necesitas publicar el admin aparte: en produccion Express sirve `apps/admin/dist` desde `/` y la app llama a la API del mismo dominio. Si usas dominios externos adicionales, ajusta `CORS_ORIGIN`.

Para un despliegue manual fuera de Railway:

```bash
./scripts/deploy.sh
```

En Windows:

```powershell
.\scripts\deploy.ps1
```

Si quieres app nativa, usa EAS Build de Expo con `EXPO_PUBLIC_API_URL` apuntando a la URL HTTPS de produccion.

## Endpoints principales

- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `GET /api/account/dashboard`
- `GET /api/account/transactions?filter=today|week|month|all`
- `POST /api/transfers`
- `GET /api/businesses`
- `GET /api/businesses/:id/menu`
- `GET /api/businesses/me`
- `POST /api/businesses/me/products`
- `PUT /api/businesses/me/products/:productId`
- `DELETE /api/businesses/me/products/:productId`
- `POST /api/businesses/me/payment-requests`
- `GET /api/businesses/me/payment-requests`
- `GET /api/payments/:code`
- `POST /api/payments/:code/pay`
- `GET /api/admin/stats`
- `GET /api/admin/users`
- `POST /api/admin/users`
- `PUT /api/admin/users/:id`
- `DELETE /api/admin/users/:id`
- `GET /api/admin/businesses`
- `POST /api/admin/businesses`
- `PUT /api/admin/businesses/:id`
- `DELETE /api/admin/businesses/:id`
- `POST /api/admin/market/open`
- `POST /api/admin/market/close`
- `POST /api/admin/economy/reset`

## Eventos de tiempo real

El cliente se conecta a Socket.IO enviando el JWT de acceso en `auth.token`.

- `balance:update`
- `transactions:update`
- `payment-request:update`
- `payment-request:create`
- `transaction:create` para administradores
- `market:update` para administradores
- `economy:reset` para administradores

## Seguridad operativa

- Nunca se aceptan cambios de saldo desde el frontend sin recalculo backend.
- Transferencias y pagos usan `prisma.$transaction`.
- Los refresh tokens se guardan hasheados en `sessions`.
- Los usuarios bloqueados no pueden autenticarse ni operar.
- Las acciones administrativas generan `audit_logs`.
- Cambia los secretos antes de exponer la API.
