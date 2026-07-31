# orita-openapi

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/57030177-e887c847-4113-482a-a4c5-34609ec90ac6)

OpenAPI 3.1 specification for the [Orita Provider Resolution API](https://orita.online).

## Live spec

| Format | URL |
|--------|-----|
| JSON | https://orita.online/openapi.json |
| YAML | https://orita.online/openapi.yaml |

## Import into your tooling

### Run in Postman
Click to import the full collection (5 folders, 15 requests, automatic variable saving):

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/57030177-e887c847-4113-482a-a4c5-34609ec90ac6)

### Postman (manual import)
1. Open Postman → Import
2. Paste: `https://orita.online/openapi.json`
3. Click Import

### Insomnia
1. Create a new collection → Import
2. Paste: `https://orita.online/openapi.json`

### Scalar / Redoc / Swagger UI
```html
<script id="api-reference" data-url="https://orita.online/openapi.json"></script>
<script src="https://cdn.jsdelivr.net/npm/@scalar/api-reference"></script>
```

### curl
```bash
curl https://orita.online/openapi.json | jq .
```

### Validate
```bash
npx @redocly/cli lint https://orita.online/openapi.json
```

## API overview

The Orita Provider Resolution API lets AI applications:

1. **Search** a provider network using structured eligibility constraints
2. **Rank** valid provider-time options with explanations
3. **Hold** a selected option while awaiting customer approval
4. **Confirm** the booking atomically with an idempotency key
5. **Synchronize** the lifecycle via signed webhooks

### Primary workflow (unknown provider)

```
POST /api/v1/resolutions       → creates resolution, returns ranked options
POST /api/v1/resolutions/:id/options/:optionId/hold  → reserves slot
POST /api/v1/resolutions/:id/confirm  → confirms booking (requires Idempotency-Key)
```

### Direct workflow (known provider)

```
GET  /api/v1/slots    → fetch available slots
POST /api/v1/bookings → create booking directly
```

## Endpoint groups

| Group | Description |
|-------|-------------|
| Resolution | `POST /resolutions`, `GET /resolutions/:id`, hold, confirm |
| Provider Graph | `POST /professionals`, `GET /professionals` |
| Direct Scheduling | `GET /slots`, `POST /bookings`, reschedule, cancel |
| Reliability | Webhooks, delivery logs, replay |

## Authentication

All endpoints require:

```
Authorization: Bearer orita_<your_api_key>
```

Get your API key at [orita.online/settings](https://orita.online/settings).

## SDKs

- Node.js: [orita-node](https://github.com/Alkilo-do/orita-node) — `npm install orita-sdk`
- Python: [orita-python](https://github.com/Alkilo-do/orita-python) — `pip install orita-sdk`
- MCP: [orita-mcp](https://github.com/Alkilo-do/orita-mcp)

## Key contract notes

- Creating a resolution does **not** create a booking
- Confirmation requires `Idempotency-Key` header
- Resolution TTL: 5 minutes
- Hold TTL: 120 seconds default, 600 seconds max
- Booking status after confirm: `pending` (client receives email, status becomes `confirmed` after client approves)
- Reschedule body: `{ date: "YYYY-MM-DD", time: "HH:MM" }` — separate fields
- Webhook payload field: `type` (not `event`)
- MCP requires `Accept: application/json, text/event-stream` header

## Resources

- [Developer docs](https://orita.online/developers)
- [API reference](https://orita.online/developers/reference)
- [Cookbooks](https://orita.online/cookbooks)
- [llms.txt](https://orita.online/llms.txt)
