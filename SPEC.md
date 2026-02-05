# Go + SvelteKit Stack Specification

Essential architecture and invariants for LLM code generation.

---

## Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Go 1.25+, Gin, pgx |
| **Frontend** | SvelteKit 2, Svelte 5, TypeScript |
| **UI** | shadcn-svelte, Tailwind, Lucide |
| **Database** | Postgres 16 |
| **Runtime** | Docker Compose |

---

## Architecture

```
┌─────────────────────────────────────────┐
│  SvelteKit SPA (TypeScript)             │
└──────────────────┬──────────────────────┘
                   │ JSON API
┌──────────────────▼──────────────────────┐
│  Go API Server (serves SPA + API)       │
└──────────────────┬──────────────────────┘
                   │ pgx
┌──────────────────▼──────────────────────┐
│  Postgres 16                            │
└─────────────────────────────────────────┘
```

**Principles:**
- Stateless API — no in-memory sessions
- Single binary serves both API and static assets
- Pure-Go deps only (`pgx`, not `lib/pq`) for `CGO_ENABLED=0`
- TypeScript strict mode everywhere

---

## Project Structure

```
project/
├── backend/
│   ├── main.go, server.go, handlers.go
│   ├── service.go, store.go, models.go
│   ├── middleware.go
│   └── migrations/*.sql
├── src/
│   ├── routes/           # SvelteKit pages
│   ├── lib/
│   │   ├── api/          # client.ts, types.ts
│   │   ├── components/ui/
│   │   └── stores/
│   └── app.css
├── docker-compose.yml
├── docker-compose.dev.yml
└── Dockerfile
```

---

## Critical Invariants

### Data Types

| Type | Go | Postgres | TypeScript/JSON |
|------|-----|----------|-----------------|
| **Money** | `string` | `NUMERIC(14,2)` | `string` |
| **Date** | `time.Time` | `TIMESTAMPTZ` | ISO 8601 string |
| **ID** | `int64` | `BIGSERIAL` | `number` |

**Never use floats for money.** Always string in API, NUMERIC in DB.

### API Response Envelope

All JSON responses follow this structure:

```json
{
  "data": { ... },
  "error": { "code": "VALIDATION_ERROR", "message": "..." },
  "meta": { "page": 1, "total": 100 }
}
```

### Error Handling

**Go:** Return errors up the stack, handle at handler level. Log with context.

**TypeScript:** Always `console.log` errors in catch blocks — never silently swallow.

```typescript
try {
  await api.items.create(data);
} catch (e) {
  console.log('handleSubmit error:', e);
  // handle error
}
```

### CSS Rules

1. **No inline styles** — Tailwind classes or `.css` files only
2. **Mobile-first** — base styles for mobile, `md:`, `lg:` for larger
3. **Dark mode** — use CSS variables that adapt to `.dark` class

### Health Endpoints

- `GET /healthz` — liveness (is process running?)
- `GET /readyz` — readiness (can serve traffic? checks DB)

---

## Key Libraries

### Go

| Purpose | Library |
|---------|---------|
| HTTP | `github.com/gin-gonic/gin` |
| Postgres | `github.com/jackc/pgx/v5` |
| Migrations | `github.com/golang-migrate/migrate/v4` |
| Logging | `log/slog` (stdlib) |

### Frontend

| Purpose | Package |
|---------|---------|
| Framework | `@sveltejs/kit`, `svelte` |
| UI | `shadcn-svelte`, `bits-ui` |
| Styling | `tailwindcss`, `tailwind-merge` |
| Icons | `lucide-svelte` |

---

## Commands

```bash
# Development
sudo docker compose -f docker-compose.dev.yml up

# Production
sudo docker compose build && sudo docker compose up -d

# Migrations
migrate -path backend/migrations -database "$DATABASE_URL" up

# Add shadcn component
npx shadcn-svelte@latest add button

# Type check
npm run check
```

---

## Related Documents

- [CONVENTIONS.md](./CONVENTIONS.md) — Code style and patterns
- [MIGRATION.md](./MIGRATION.md) — Python→Go conversion guide
- [ARCHITECTURE.md](./ARCHITECTURE.md) — Detailed system design
- [AUTH.md](./AUTH.md) — Authelia integration
- [API.md](./API.md) — Full API reference
