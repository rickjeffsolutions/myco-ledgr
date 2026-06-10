# MycoLedgr Pro — REST API Reference

**Base URL:** `https://api.mycoledgr.pro/v2`

> **NOTE (2am, Tomas here):** some of these endpoints changed in v2 and I haven't updated all the curl examples yet. If something 401s on you, check that you're using the v2 base path and NOT the old `api.mycoledgr.io` domain (that's dead, DNS is gone, Priya killed it in March). also the `/incidents` resource got renamed from `/contamination_events` — old path still redirects for now but don't rely on it

**Auth:** Bearer token in the `Authorization` header. Get your token from the dashboard under Settings > API Keys.

```
Authorization: Bearer <your_token>
```

---

## Spawn Batches

### `GET /spawn_batches`

List all spawn batches. Supports filtering and pagination.

**Query params:**

| param | type | description |
|---|---|---|
| `status` | string | `active`, `quarantine`, `disposed`, `complete` |
| `strain_id` | uuid | filter by strain |
| `supplier_id` | uuid | filter by grain supplier |
| `created_after` | ISO8601 | e.g. `2026-01-01T00:00:00Z` |
| `page` | int | default 1 |
| `per_page` | int | max 100, default 25 |

**Example:**

```bash
curl -X GET \
  "https://api.mycoledgr.pro/v2/spawn_batches?status=active&per_page=10" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ"
```

> TODO: add `grain_type` filter, Dmitri keeps asking for it — JIRA-8827

**Response:**

```json
{
  "data": [
    {
      "id": "b3e7f021-4a9c-4d12-8e55-1f0d6b3c2a88",
      "batch_code": "SP-2026-0441",
      "strain_id": "a1f2...",
      "strain_name": "Golden Teacher",
      "grain_type": "rye",
      "supplier_id": "c9d0...",
      "status": "active",
      "inoculation_date": "2026-05-14",
      "expected_colonization_date": "2026-05-28",
      "bags_total": 120,
      "bags_contaminated": 3,
      "created_at": "2026-05-14T22:47:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 10,
    "total": 47
  }
}
```

---

### `POST /spawn_batches`

Create a new spawn batch record.

**Body (JSON):**

| field | required | description |
|---|---|---|
| `batch_code` | yes | your internal batch code, must be unique |
| `strain_id` | yes | UUID of the strain record |
| `supplier_id` | yes | UUID of the grain supplier |
| `grain_type` | yes | `rye`, `wheat`, `oats`, `millet`, `corn`, `sorghum` |
| `bags_total` | yes | integer |
| `inoculation_date` | yes | ISO8601 date |
| `notes` | no | freetext, markdown ok |
| `sterilization_method` | no | `autoclave`, `pc`, `tyndallization` — we added tyndal support in v2.3, if you're on v2.2 this field silently drops |

**Example:**

```bash
curl -X POST \
  "https://api.mycoledgr.pro/v2/spawn_batches" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  -H "Content-Type: application/json" \
  -d '{
    "batch_code": "SP-2026-0442",
    "strain_id": "a1f2c3d4-e5f6-7890-abcd-ef1234567890",
    "supplier_id": "b2e3f4a5-c6d7-8901-bcde-f01234567891",
    "grain_type": "rye",
    "bags_total": 200,
    "inoculation_date": "2026-06-10",
    "sterilization_method": "autoclave"
  }'
```

**Response:** `201 Created` + the created batch object.

---

### `GET /spawn_batches/:id`

Fetch a single batch by UUID or batch_code. yeah you can use the human-readable code, I specifically built that in because UUIDs in CLI are miserable

```bash
curl -X GET \
  "https://api.mycoledgr.pro/v2/spawn_batches/SP-2026-0441" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ"
```

---

### `PATCH /spawn_batches/:id`

Update a batch. Only supply fields you're changing.

**Common use cases:**
- Update `status` to `quarantine` when you're suspicious
- Log `bags_contaminated` count after inspection
- Close out with `status: complete`

```bash
curl -X PATCH \
  "https://api.mycoledgr.pro/v2/spawn_batches/SP-2026-0441" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  -H "Content-Type: application/json" \
  -d '{"status": "quarantine", "bags_contaminated": 7}'
```

---

### `DELETE /spawn_batches/:id`

Soft delete only. We don't hard-delete batch records because of traceability requirements. The record stays in the DB with `deleted_at` set and is excluded from all list responses unless you pass `include_deleted=true`. Fatima made this call, I still think we should have a hard delete option for GDPR but that's CR-2291 and it's been open since November.

```bash
curl -X DELETE \
  "https://api.mycoledgr.pro/v2/spawn_batches/SP-2026-0441" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ"
```

Response: `204 No Content`

---

## Contamination Incidents

> these used to be called "contamination_events" — I'm still mad about renaming them but apparently "incidents" is "more enterprise" 🙃

### `GET /incidents`

List contamination incidents.

**Query params:**

| param | type | notes |
|---|---|---|
| `batch_id` | uuid or batch_code | filter by affected batch |
| `contaminant_type` | string | see enum below |
| `severity` | string | `low`, `medium`, `high`, `catastrophic` |
| `resolved` | bool | `true` / `false` |
| `room_id` | uuid | filter by grow room — blocked since March 14, see below |

> ⚠️ `room_id` filter is BROKEN as of 2026-03-14 due to the room schema migration (#441). It silently returns all rooms right now. Lev is fixing it. Do not use in production logic. Lo siento.

**Contaminant types enum:** `trichoderma`, `cobweb_mold`, `bacterial_blotch`, `green_mold`, `black_mold`, `pin_mold`, `unknown`

```bash
curl -X GET \
  "https://api.mycoledgr.pro/v2/incidents?batch_id=SP-2026-0441&severity=high" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ"
```

---

### `POST /incidents`

Log a new contamination incident.

| field | required | notes |
|---|---|---|
| `batch_id` | yes | UUID or batch_code |
| `contaminant_type` | yes | see enum above |
| `severity` | yes | |
| `bags_affected` | yes | integer |
| `detected_at` | yes | ISO8601 datetime |
| `room_id` | no | UUID of grow room |
| `notes` | no | describe what you saw, photos coming in v2.5 (allegedly) |
| `action_taken` | no | freetext — what did you do about it |

```bash
curl -X POST \
  "https://api.mycoledgr.pro/v2/incidents" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  -H "Content-Type: application/json" \
  -d '{
    "batch_id": "SP-2026-0441",
    "contaminant_type": "trichoderma",
    "severity": "high",
    "bags_affected": 15,
    "detected_at": "2026-06-09T07:30:00Z",
    "notes": "green patches starting on right side of bag, caught early thankfully",
    "action_taken": "isolated to shelf C3, notified team via Slack"
  }'
```

**Response:** `201 Created`

```json
{
  "id": "e9c4a817-2b3f-4d56-9012-34e5f6a7b8c9",
  "batch_id": "b3e7f021-...",
  "batch_code": "SP-2026-0441",
  "contaminant_type": "trichoderma",
  "severity": "high",
  "bags_affected": 15,
  "detected_at": "2026-06-09T07:30:00Z",
  "resolved": false,
  "resolution_notes": null,
  "created_at": "2026-06-09T08:14:22Z"
}
```

---

### `PATCH /incidents/:id/resolve`

Mark an incident as resolved. Separate endpoint from the main PATCH because we want a required `resolution_notes` field and I didn't want to make it conditionally required on the main update — that way lies madness.

```bash
curl -X PATCH \
  "https://api.mycoledgr.pro/v2/incidents/e9c4a817-2b3f-4d56-9012-34e5f6a7b8c9/resolve" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  -H "Content-Type: application/json" \
  -d '{
    "resolution_notes": "pulled 15 bags, rest of batch clean, continuing",
    "resolved_at": "2026-06-10T06:00:00Z"
  }'
```

---

## Traceability Records

این بخش مهم‌ترین بخش APIه. every single movement, state change, and decision for a batch flows through here. regulatory folks love this endpoint.

### `GET /traceability`

Returns the full audit trail. Can be filtered by batch or incident.

**Query params:**

| param | type |
|---|---|
| `batch_id` | uuid or batch_code |
| `incident_id` | uuid |
| `event_type` | string — see enum |
| `after` | ISO8601 |
| `before` | ISO8601 |
| `actor_id` | uuid — user who triggered the event |

**Event type enum:** `batch_created`, `status_changed`, `contamination_logged`, `contamination_resolved`, `bag_count_updated`, `batch_transferred`, `batch_disposed`, `note_added`

```bash
curl -X GET \
  "https://api.mycoledgr.pro/v2/traceability?batch_id=SP-2026-0441" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ"
```

**Response:**

```json
{
  "data": [
    {
      "id": "t1a2b3c4-...",
      "batch_id": "b3e7f021-...",
      "batch_code": "SP-2026-0441",
      "event_type": "status_changed",
      "event_data": {
        "from": "active",
        "to": "quarantine"
      },
      "actor_id": "u8f9a0b1-...",
      "actor_name": "tomas.hradek",
      "occurred_at": "2026-06-09T07:35:00Z"
    }
  ],
  "meta": {
    "total": 12
  }
}
```

---

### `POST /traceability`

Manually log a traceability event. Most events are created automatically by other endpoints — you'd only use this directly if you're importing historical data or logging something that doesn't fit the normal flow.

```bash
curl -X POST \
  "https://api.mycoledgr.pro/v2/traceability" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  -H "Content-Type: application/json" \
  -d '{
    "batch_id": "SP-2026-0441",
    "event_type": "note_added",
    "event_data": {
      "note": "visual inspection passed, smell test clean"
    },
    "occurred_at": "2026-06-10T06:00:00Z"
  }'
```

> NOTE: manually posted events are flagged with `manual: true` in the record. can't post `batch_created` or `batch_disposed` manually — those are system-only. you'll get a 422 if you try.

---

### `GET /traceability/export`

Export a full chain-of-custody PDF report for a batch. Useful for audits, supplier disputes, or just convincing your business partner you have your shit together.

**Query params:**

| param | required | notes |
|---|---|---|
| `batch_id` | yes | |
| `format` | no | `pdf` (default) or `csv` |
| `include_incidents` | no | bool, default true |

```bash
curl -X GET \
  "https://api.mycoledgr.pro/v2/traceability/export?batch_id=SP-2026-0441&format=pdf" \
  -H "Authorization: Bearer mlp_tok_9xKv2wBnTq4RpL8mYj3cF0eHaD7sU5iZ" \
  --output batch_SP-2026-0441_coc.pdf
```

Response: binary stream with `Content-Type: application/pdf`. Or a 500 if the PDF renderer is having a moment (it does this sometimes, JIRA-9103, Lev is also looking at this one apparently).

---

## Errors

Standard HTTP codes. Error bodies look like:

```json
{
  "error": "validation_failed",
  "message": "bags_total must be a positive integer",
  "field": "bags_total"
}
```

| code | meaning |
|---|---|
| `400` | bad request / validation error |
| `401` | bad or expired token |
| `403` | you don't have permission for this resource |
| `404` | not found — if you're hitting this on batches that exist, double check you're using the UUID not some other id field |
| `409` | conflict — usually duplicate batch_code |
| `422` | semantically invalid (e.g., trying to manually log a system event) |
| `429` | rate limited — 1000 req/hour per token, contact us if you need more |
| `500` | our fault, not yours. Sentry is supposed to catch these but just ping us on Discord too |

---

## Webhooks

> not documented here yet. see `docs/webhooks.md` if Priya has written it by the time you read this.

---

*last updated: 2026-06-10 (by Tomas, also 2am, obviously)*