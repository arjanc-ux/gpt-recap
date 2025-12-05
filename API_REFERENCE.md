# ChatGPT Wrapped API Reference

This document describes the REST API endpoints for ChatGPT Wrapped. All endpoints are prefixed with `/api/v1` unless otherwise noted.

## Table of Contents
- [Authentication](#authentication)
- [Uploads](#uploads)
- [Reports](#reports)
- [User Management](#user-management)
- [Admin](#admin)
- [WebSocket Events](#websocket-events)
- [Errors](#errors)

## Authentication

### POST `/api/v1/auth/signup`

Create a new user.

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "StrongPassword123!",
  "consent": true
}
```

**Response**
```json
{
  "user_id": "uuid",
  "access_token": "jwt",
  "refresh_token": "jwt"
}
```

### POST `/api/v1/auth/login`

Authenticate and receive tokens.

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "StrongPassword123!"
}
```

**Response**
```json
{
  "access_token": "jwt",
  "refresh_token": "jwt"
}
```

### POST `/api/v1/auth/refresh`

Get a new access token using refresh token.

**Request Body**
```json
{
  "refresh_token": "jwt"
}
```

**Response**
```json
{
  "access_token": "jwt"
}
```

## Uploads

### POST `/api/v1/uploads`

Upload a ChatGPT export file.

**Headers**
```
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**Body (multipart/form-data)**
- `file`: JSON or ZIP export (max size 200 MB)
- `period` (optional): e.g., `2024`
- `retain_raw_upload` (optional bool): retain raw file beyond default retention

**Response**
```json
{
  "upload_id": "uuid",
  "status": "queued"
}
```

### GET `/api/v1/uploads/{upload_id}/status`

Check processing status.

**Response**
```json
{
  "upload_id": "uuid",
  "status": "queued|parsing|enriching|done|failed",
  "progress": 42,
  "message": "Parsing conversations"
}
```

### DELETE `/api/v1/uploads/{upload_id}`

Cancel a pending upload (if still processing).

**Response**
```json
{
  "upload_id": "uuid",
  "deleted": true
}
```

## Reports

### GET `/api/v1/reports/{user_id}`

Fetch the latest wrapped report for a user.

**Query Parameters**
- `period` (optional): `YYYY`, `YYYY-Qn`, or custom label
- `refresh` (optional bool): force recompute

**Response**
```json
{
  "summary": {
    "total_messages": 1234,
    "tokens": 45678,
    "top_prompt": "...",
    "longest_conversation_minutes": 42,
    "most_used_model": "gpt-4"
  },
  "top_prompts": [
    { "prompt": "...", "count": 12 }
  ],
  "top_topics": [
    { "topic": "productivity", "score": 0.92 }
  ],
  "time_of_day": { "hour_counts": [0, 3, 10, ...] },
  "weekday_activity": { "weekday_counts": {"Mon": 12, ...} },
  "models": [
    { "model": "gpt-4", "message_count": 900 }
  ],
  "cards": [
    { "type": "summary", "image_url": "https://.../summary.png" }
  ],
  "computed_at": "2024-11-15T12:00:00Z"
}
```

### POST `/api/v1/reports/{user_id}/share`

Generate shareable cards.

**Request Body**
```json
{
  "period": "2024",
  "templates": ["summary", "top_prompt"],
  "redact_pii": true
}
```

**Response**
```json
{
  "cards": [
    {
      "type": "summary",
      "image_url": "https://cdn.example.com/cards/user/2024/summary.png",
      "expires_at": "2024-12-01T00:00:00Z"
    }
  ]
}
```

## User Management

### GET `/api/v1/users/me`

Retrieve current user profile.

**Response**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "preferences": {
    "redact_pii": true,
    "enrichment_enabled": false
  },
  "consent_timestamp": "2024-01-01T12:00:00Z"
}
```

### PATCH `/api/v1/users/me`

Update user preferences.

**Request Body**
```json
{
  "preferences": {
    "redact_pii": false,
    "enrichment_enabled": true
  }
}
```

### POST `/api/v1/users/{user_id}/export`

Download processed metrics and anonymized data.

**Response**
Returns `application/json` file with metrics and metadata.

### POST `/api/v1/users/{user_id}/delete`

Delete all user data.

**Request Body (optional)**
```json
{
  "reason": "no_longer_needed"
}
```

**Response**
```json
{
  "deleted": true,
  "timestamp": "2024-11-20T15:30:00Z"
}
```

## Admin

### POST `/api/v1/admin/recompute`

Recompute metrics for one or more users. Requires admin token with `admin:recompute` scope.

**Request Body**
```json
{
  "user_ids": ["uuid-1", "uuid-2"],
  "period": "2024"
}
```

**Response**
```json
{
  "enqueued": 2,
  "period": "2024"
}
```

### GET `/api/v1/admin/users`

List users with filters (admin only).

**Query Params**
- `status`: `active|deleted`
- `limit`: default 50
- `offset`: default 0

## WebSocket Events

`GET /api/v1/uploads/{upload_id}/events`

**Events**
```json
{
  "event": "status_update",
  "upload_id": "uuid",
  "status": "parsing",
  "progress": 55,
  "message": "Parsing conversation 12 of 45"
}
```

Other event types: `completed`, `failed`, `card_ready`.

## Errors

All errors follow this structure:

```json
{
  "detail": "Human-readable message",
  "code": "error_code",
  "status": 400,
  "errors": [
    { "field": "file", "message": "File too large" }
  ]
}
```

**Common Error Codes**

| Code | HTTP Status | Description |
| --- | --- | --- |
| `auth.invalid_credentials` | 401 | Wrong email/password |
| `auth.token_expired` | 401 | JWT expired |
| `upload.unsupported_type` | 400 | File type invalid |
| `upload.too_large` | 413 | File exceeds size limit |
| `report.not_ready` | 404 | Metrics not yet computed |
| `user.not_found` | 404 | User does not exist |
| `delete.in_progress` | 409 | Deletion already running |

## Rate Limits

- Uploads: 10 per hour per user
- Reports: 60 per minute per user
- Share card generation: 5 per minute per user
- Admin recompute: 30 per hour per admin

If rate limit exceeded:

```json
{
  "detail": "Rate limit exceeded. Try again in 30 seconds.",
  "code": "rate_limit"
}
```

## Versioning

- Current API version: `v1`
- Version is encoded in URL (`/api/v1/...`)
- Breaking changes will increment version (v2)

## SDKs & Clients

### JavaScript (Axios)

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  withCredentials: true,
});

export async function uploadExport(file: File) {
  const formData = new FormData();
  formData.append('file', file);

  const { data } = await api.post('/api/v1/uploads', formData, {
    headers: { 'Content-Type': 'multipart/form-data' }
  });

  return data;
}
```

### Python (Requests)

```python
import requests

def get_report(user_id: str, period: str):
    response = requests.get(
        f"https://api.example.com/api/v1/reports/{user_id}",
        params={"period": period},
        headers={"Authorization": f"Bearer {token}"}
    )
    response.raise_for_status()
    return response.json()
```

## Pagination

Endpoints returning lists include pagination metadata:

```json
{
  "items": [...],
  "pagination": {
    "total": 120,
    "limit": 25,
    "offset": 0,
    "next": "/api/v1/uploads?limit=25&offset=25"
  }
}
```

## Filtering & Sorting

Use query params:

```
GET /api/v1/uploads?status=done&sort=-created_at
```

- `sort` supports `created_at`, `status`, with optional `-` for descending
- Multiple filters can be combined

## Webhooks (Future)

Planned webhook events:
- `upload.completed`
- `upload.failed`
- `report.ready`
- `user.deleted`

Webhook payload example:

```json
{
  "event": "report.ready",
  "user_id": "uuid",
  "period": "2024",
  "report_url": "https://api.example.com/api/v1/reports/uuid?period=2024",
  "timestamp": "2024-11-20T12:00:00Z"
}
```

---

For full schema definitions, refer to the autogenerated OpenAPI docs at `/docs`.
