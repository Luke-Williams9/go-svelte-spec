# Python to Go+SvelteKit Migration Guide

Reference for converting Python/FastAPI projects to this stack.

---

## FastAPI → Go Mapping

| Python/FastAPI | Go Equivalent |
|----------------|---------------|
| `@app.get("/items")` | `r.GET("/items", handler)` |
| `async def` | Regular function (Go has goroutines) |
| Pydantic `BaseModel` | Go struct with json tags |
| `request.json()` | `c.BindJSON(&req)` |
| `Response(content, status_code)` | `c.JSON(status, data)` |
| `Depends(get_db)` | Inject via Service struct |
| SQLAlchemy model | Struct + pgx queries |
| `alembic upgrade` | `migrate up` |

---

## Example Conversion

### Python (FastAPI)

```python
from pydantic import BaseModel
from fastapi import FastAPI, HTTPException

class ItemCreate(BaseModel):
    name: str
    amount: str

@app.post("/items")
async def create_item(item: ItemCreate, db: Session = Depends(get_db)):
    db_item = Item(name=item.name, amount=item.amount)
    db.add(db_item)
    db.commit()
    db.refresh(db_item)
    return db_item
```

### Go

```go
type CreateItemRequest struct {
    Name   string `json:"name" binding:"required"`
    Amount string `json:"amount" binding:"required"`
}

func (s *Service) CreateItem(c *gin.Context) {
    var req CreateItemRequest
    if err := c.BindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    
    item, err := s.store.CreateItem(c.Request.Context(), req.Name, req.Amount)
    if err != nil {
        c.JSON(500, gin.H{"error": "Failed to create item"})
        return
    }
    
    c.JSON(201, gin.H{"data": item})
}
```

---

## Jinja2 → SvelteKit Mapping

| Jinja2 | SvelteKit |
|--------|-----------|
| `{{ variable }}` | `{variable}` |
| `{% for item in items %}` | `{#each items as item}` |
| `{% if condition %}` | `{#if condition}` |
| `{% extends "base.html" %}` | `+layout.svelte` |
| `{% include "partial.html" %}` | `<Component />` |
| `url_for('route')` | `href="/route"` or `goto('/route')` |

---

## Migration Checklist

1. **Models** — Convert Pydantic/SQLAlchemy to Go structs
2. **Routes** — Map FastAPI decorators to Gin handlers
3. **Database** — Convert SQLAlchemy queries to pgx
4. **Templates** — Rewrite Jinja2 as Svelte components
5. **API Client** — Create typed TypeScript client in `$lib/api/`
6. **Tests** — Convert pytest to Go tests + Playwright E2E

---

## Key Differences

| Aspect | Python/FastAPI | Go + SvelteKit |
|--------|----------------|----------------|
| Runtime | Uvicorn process | Static binary |
| ORM | SQLAlchemy | Raw SQL with pgx |
| Templates | Server-rendered Jinja2 | Client SPA |
| Container size | ~50MB | ~10MB |
| Dependencies | pip/venv | go mod |
