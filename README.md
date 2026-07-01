# Infinite White Space

A modular real-time multiplayer 3D sandbox with no character avatars. Users move as a free-flying camera, draw on surfaces or in mid-air, place text/images/post-it notes, and communicate through permanently stored chat.

## Architecture

- **Client:** React + TypeScript + Vite + React Three Fiber + Drei + Tailwind CSS + Zustand.
- **Authoritative server:** Node.js + Express + Socket.IO. The server validates ownership, locks, rate limits, payload size, object versions, and admin privileges.
- **Persistence:** PostgreSQL. A stroke is stored as metadata plus ordered `stroke_segments`, allowing long drawings to be checkpointed while the mouse is still held down.
- **Spatial streaming:** The world is partitioned into 50 m 3D chunks. Clients subscribe to the 27 chunks around their camera.
- **Uploads:** Local disk in development; Supabase Storage in production.
- **Horizontal scaling:** Optional Socket.IO Redis adapter. The client uses WebSocket-only transport.

## Database model

- `worlds`: independent persistent worlds and settings.
- `app_users`: guest identities issued by the server.
- `strokes`: style, ownership, lock status, chunk and bounding box.
- `stroke_segments`: ordered point batches persisted during drawing.
- `scene_objects`: 3D text, images and post-it notes with transform and JSON payload.
- `chat_messages`: permanent paginated chat with soft deletion.
- `locked_regions`: spherical or AABB no-draw/no-edit areas.
- `world_events`: ordered durable event sequence for audit/catch-up extensions.
- `moderation_audit`: immutable admin action history.

The SQL is in `database/001_init.sql`.

## Local setup

Requirements: Node.js 22+, npm 10+, Docker.

```bash
cp .env.example .env
docker compose up -d postgres
npm install
npm run db:migrate
npm run dev
```

Open `http://localhost:5173`.

Vite reads environment files from `apps/web`. Create `apps/web/.env.local`:

```env
VITE_SERVER_URL=http://localhost:4000
VITE_WORLD_ID=00000000-0000-0000-0000-000000000001
```

### Admin setup

The chat command is:

```text
/admin login <password>
```

For local compatibility, set `ADMIN_LOGIN_PASSWORD` in `.env`. To use the requested command `/admin login Bushra`, set that local environment value to `Bushra`.

For production, never use a plain-text password variable. Generate an Argon2id hash:

```bash
npm run admin:hash -- "a-long-unique-admin-password"
```

Store the output as `ADMIN_PASSWORD_HASH` and remove `ADMIN_LOGIN_PASSWORD`.

The supplied JWT string `MT2600030026407` is already exposed and too short for a production signing key. It may be placed in a local `.env` for compatibility, but production must use a newly generated secret of at least 32 random bytes, for example:

```bash
openssl rand -base64 48
```

## Supabase production configuration

1. Create a Supabase project and run `database/001_init.sql` in the SQL editor.
2. Create a public Storage bucket named `world-assets`, or change `SUPABASE_STORAGE_BUCKET`.
3. Configure the server only with the service-role key. Never expose this key to Vite.
4. Set:

```env
STORAGE_DRIVER=supabase
SUPABASE_URL=https://PROJECT.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
SUPABASE_STORAGE_BUCKET=world-assets
DATABASE_URL=postgresql://...
```

The application writes through the Node server, not directly from the browser. If browser-side Supabase access is added later, enable strict RLS before exposing tables.

## Deployment

### Web

Deploy `apps/web` to Vercel, Cloudflare Pages, Netlify or any static host. Build command:

```bash
npm install && npm --workspace @iws/web run build
```

Output directory: `apps/web/dist`.

Set `VITE_SERVER_URL` to the HTTPS backend URL.

### Server

Deploy the repository to Railway, Render, Fly.io, ECS or Kubernetes with WebSocket support. Build and start:

```bash
npm install
npm --workspace @iws/server run build
npm --workspace @iws/server run start
```

Set `CLIENT_ORIGIN` to the exact frontend origin. Run the migration once during deployment.

For multiple server replicas, set `REDIS_URL`. Socket.IO broadcasts then travel through Redis. The included configuration forces WebSocket transport, avoiding long-polling stickiness requirements. A load balancer must still support WebSocket upgrades and long idle timeouts.

## Security and production hardening

- Put the backend behind TLS and a reverse proxy.
- Replace guest sessions with Supabase Auth or another verified identity provider when ownership must survive device changes.
- Run antivirus/content moderation on uploaded images before making them public.
- Add per-world quotas for point count, storage, messages and uploads.
- Keep soft-deleted data for audit, then purge it through a scheduled retention job.
- Use PostGIS or spatial partition tables when a world reaches millions of entities.
- Generate mesh geometry in Web Workers and use LOD/line batching for very large scenes.
- Use object-storage signed delivery or a CDN for private worlds.
- Add profanity filtering, user blocking, bans and moderator roles before public launch.

## Core Socket.IO protocol

Client to server:

- `world:join`, `chunks:subscribe`, `presence:update`
- `stroke:start`, `stroke:append`, `stroke:finish`, `stroke:delete`, `stroke:restore`
- `object:create`, `object:update`, `object:delete`, `object:restore`
- `chat:send`, `chat:history`
- `admin:authenticate`, `admin:entity-lock`, `admin:chat-delete`, `admin:region-create`, `admin:region-delete`

Server broadcasts only after the database transaction succeeds. Presence is deliberately volatile and not stored.

## Current starter limitations

This repository is a production-oriented foundation, not a finished commercial game. It implements the requested core mechanics, but large public deployment still needs automated tests, observability, abuse prevention, image moderation, database backups, origin rebasing for extreme camera distances, and GPU performance profiling on low-end devices.
