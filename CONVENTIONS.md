# Code Conventions

Rules for consistent, maintainable code across Go backend and SvelteKit frontend.

---

## Go Backend

### File Organization

| File | Purpose |
|------|---------|
| `main.go` | Entry point, config loading |
| `server.go` | HTTP setup, graceful shutdown |
| `handlers.go` | Route handlers |
| `service.go` | Business logic |
| `store.go` | Database access (pgx) |
| `models.go` | Shared structs |
| `middleware.go` | HTTP middleware |

### Naming

- **Handlers**: `func (s *Service) GetItem(c *gin.Context)` — verb + noun
- **Store methods**: `func (s *Store) CreateItem(ctx, ...)` — CRUD verb + model
- **Request structs**: `CreateItemRequest`, `UpdateItemRequest`
- **Keep exported names PascalCase**, unexported camelCase

### Error Handling

- Return errors up the stack; handle at handler level
- Log errors with context: `slog.Error("store.CreateItem", "err", err, "name", name)`
- Never expose internal errors to clients — return generic messages with error codes

### Database

- Use `pgx` (pure-Go, CGO_ENABLED=0 compatible)
- Money as `NUMERIC(14,2)` in Postgres, `string` in Go/JSON
- Dates as `TIMESTAMPTZ`, serialize as ISO 8601

---

## SvelteKit Frontend

### File Organization

| File | Purpose |
|------|---------|
| `+page.svelte` | Page component |
| `+page.ts` | Page data loader |
| `+layout.svelte` | Layout wrapper |
| `$lib/api/client.ts` | Typed API client |
| `$lib/api/types.ts` | TypeScript interfaces (mirror Go models) |
| `$lib/stores/*.ts` | Svelte stores |
| `$lib/components/ui/` | shadcn-svelte components |

### TypeScript

- **Strict mode** always enabled
- Mirror Go model names in TypeScript interfaces
- Use `string` for decimals and ISO dates (never `number` for money)

### Error Handling

```typescript
try {
  await api.items.create(data);
} catch (e) {
  console.log('handleSubmit error:', e);  // ALWAYS log
  errorMessage = e instanceof Error ? e.message : 'Unknown error';
}
```

- **Never silently swallow errors** — always `console.log` in catch blocks
- Use descriptive prefixes: `console.log('ComponentName: action failed', e)`

### State Management

- Component state: Svelte 5 runes (`$state`, `$derived`)
- Cross-component state: Svelte stores in `$lib/stores/`
- Persist to localStorage when needed (see patterns in SPEC.md)

---

## CSS & Styling

### Rules

1. **No inline styles** — use Tailwind classes or `.css` files
2. **Mobile-first** — base styles for mobile, override with `md:`, `lg:`
3. **Use CSS variables** — defined in `app.css` for theming
4. **Dark mode** — styles adapt via `.dark` class on root

### File Organization

```
src/
├── app.css              # Global styles, Tailwind imports
└── lib/styles/          # Optional split files
    ├── base.css
    └── themes.css
```

---

## API Conventions

### Response Envelope

```json
{
  "data": { ... },
  "error": { "code": "VALIDATION_ERROR", "message": "..." },
  "meta": { "page": 1, "total": 100 }
}
```

### Data Types in JSON

| Type | Format | Example |
|------|--------|---------|
| Money | String | `"123.45"` |
| Date | ISO 8601 | `"2025-01-15"` |
| DateTime | ISO 8601 | `"2025-01-15T14:30:00Z"` |

### Idempotency

- Accept `Idempotency-Key` header for POST/PUT with side effects
- Cache and replay results for 24h

---

## Logging

### Go

```go
slog.Info("request completed",
    "method", r.Method,
    "path", r.URL.Path,
    "status", status,
    "duration_ms", duration.Milliseconds(),
)
```

### Frontend

- Debug logs: `console.log('context: message', data)`
- Error logs: Always in catch blocks
- Remove or gate debug logs before production

---

## Testing

### Go

```bash
go test ./backend/... -v
```

- Table-driven tests preferred
- Mock store for handler tests

### Frontend

```bash
npm run check          # TypeScript
npx playwright test    # E2E
```

- Test across Chrome, Firefox, WebKit with Playwright
