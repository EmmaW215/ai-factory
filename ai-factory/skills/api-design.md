# Skill: api-design
# Purpose: REST API design standards for AI Factory backend services.
# Apply when: Designing new endpoints, revising API contracts, or reviewing API consistency.
# Last updated: March 2026

---

## Design Principles

1. Resource-first endpoint naming (`/activities`, `/subscriptions`).
2. Use HTTP methods semantically (GET read, POST create, PATCH update, DELETE remove).
3. Keep response schemas stable and explicit.
4. Return machine-readable error payloads with actionable messages.
5. Version only when breaking contract (`/v1` baseline, `/v2` when required).

---

## Endpoint Naming Rules

- Use plural nouns for collections: `/activities`
- Use identifier path for single resource: `/activities/{activity_id}`
- Use query params for filters, not custom path suffixes:
  - Good: `/activities?city=Oakville&days=3`
  - Avoid: `/activities/by-city/oakville`

---

## Request and Response Contract

## Request

- Validate all inputs (city enum, day bounds, page bounds).
- Reject unknown or malformed inputs with `400` or `422`.

## Response (success)

```json
{
  "data": [],
  "meta": {
    "count": 0,
    "request_id": "req_123"
  }
}
```

## Response (error)

```json
{
  "error": {
    "code": "INVALID_CITY",
    "message": "City must be one of Oakville, Burlington, Mississauga.",
    "request_id": "req_123"
  }
}
```

---

## Status Code Baseline

- `200` - Read success
- `201` - Create success
- `204` - Delete success without payload
- `400` - Invalid client input
- `401` - Missing or invalid authentication
- `403` - Authenticated but unauthorized
- `404` - Resource not found
- `409` - Conflict (duplicate or state conflict)
- `422` - Validation error
- `429` - Rate limit exceeded
- `500` - Internal server error
- `503` - Dependency unavailable

---

## Pagination and Filtering

For list endpoints expected to grow:

- Inputs: `page`, `page_size`, domain filters (`city`, `date_from`, `date_to`)
- Defaults: `page=1`, `page_size=20`
- Limits: `page_size <= 100`

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total": 0,
    "has_next": false
  }
}
```

---

## Compatibility Rules

Breaking changes require:

1. New endpoint version or compatibility shim.
2. Changelog entry describing migration.
3. Deprecation notice with removal date.

Non-breaking changes allowed:

- Add optional fields
- Add new endpoints
- Expand enum only if consumers can tolerate it

---

## API Review Checklist

- [ ] Endpoint names are resource-oriented
- [ ] Status codes match semantics
- [ ] Request validation is strict
- [ ] Error schema is consistent across routes
- [ ] Pagination exists where needed
- [ ] No secret values in payload or logs
- [ ] Contract examples documented in route docstrings or OpenAPI
