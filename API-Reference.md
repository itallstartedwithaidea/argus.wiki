# API Reference

All endpoints are available at `https://argus.googleadsagent.ai/api/`

---

## Public Endpoints

### POST /api/analyze
Submit any URL for full analysis. Returns immediately with a job ID for polling.

**Request:**
```json
{
  "url": "https://linkedin.com/in/username",
  "engines": ["all"],
  "notify_email": "you@example.com"
}
```

**Response (202):**
```json
{
  "status": "queued",
  "submission_id": "uuid",
  "message": "Analysis queued. Check back in 10-15 seconds.",
  "poll_url": "/api/submission/uuid"
}
```

---

### GET /api/score
Quick score lookup — used by the browser extension. Returns cached score if available, queues for analysis if not.

**Request:**
```
GET /api/score?platform=linkedin&handle=username
GET /api/score?url=https://linkedin.com/in/username
```

**Response (200 — scored):**
```json
{
  "trust_score": 18,
  "confidence": 91,
  "risk_level": "critical",
  "verdict_summary": "Critical risk profile. Primary flags: image, network analysis.",
  "signals": {
    "image": { "score": 12, "reason": "GAN artifacts detected" },
    "behavioral": { "score": 20, "reason": "11 days old, 340 posts" },
    "text": { "score": 35, "reason": "78% AI probability" },
    "network": { "score": 8, "reason": "89% new connections, 3 flagged clusters" }
  },
  "page_url": "https://argus.googleadsagent.ai/profiles/linkedin-username-abc12"
}
```

**Response (202 — not yet analyzed):**
```json
{
  "status": "not_analyzed",
  "message": "Queued for analysis"
}
```

---

### POST /api/submit
Community submission — goes to admin approval queue before publishing.

**Request:**
```json
{
  "url": "https://linkedin.com/in/suspicious-profile",
  "reason": "Reached out as recruiter, no verifiable history",
  "submitter_email": "reporter@example.com",
  "notify_on_publish": true
}
```

**Response (202):**
```json
{
  "status": "submitted",
  "submission_id": "uuid",
  "message": "Received. Team reviews before publishing."
}
```

---

### POST /api/dispute
Submit a dispute or opt-out request.

**Request:**
```json
{
  "profile_id": "uuid",
  "claimant_name": "Jane Smith",
  "claimant_email": "jane@example.com",
  "dispute_type": "false_positive",
  "reason": "This is my real account. I have government ID and employer confirmation."
}
```

**Response (201):**
```json
{
  "status": "received",
  "dispute_id": "uuid",
  "message": "Reviewed within 14 business days. You will be contacted at jane@example.com."
}
```

---

### POST /api/report
Community flag — adds to the community report count on a profile page.

**Request:**
```json
{
  "profile_id": "uuid",
  "report_reason": "Sent me a suspicious investment pitch"
}
```

---

### GET /api/profile/:platform/:handle
Get public profile data including score and signals.

**Response:**
```json
{
  "platform": "linkedin",
  "handle": "username",
  "display_name": "John Doe",
  "trust_score": 18,
  "confidence": 91,
  "risk_level": "critical",
  "verdict_summary": "...",
  "signals": { ... },
  "published_at": "2026-03-08T00:00:00Z",
  "dispute_count": 0,
  "community_report_count": 3,
  "slug": "linkedin-username-abc12"
}
```

---

## Admin Endpoints
All admin endpoints require `X-Admin-Key: [your key]` header.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/admin/queue` | Pending submissions awaiting approval |
| `POST` | `/api/admin/approve` | Approve + publish a submission |
| `POST` | `/api/admin/reject` | Reject a submission |
| `GET` | `/api/admin/disputes` | Pending disputes |
| `POST` | `/api/admin/dispute/resolve` | Approve or reject a dispute |

---

## Rate Limits

| Tier | Limit | Window |
|------|-------|--------|
| Public analyze/submit | 10 requests | Per IP per hour |
| Score lookup (extension) | 100 requests | Per IP per hour |
| Community reports | 5 reports | Per IP per hour |
| Admin endpoints | No limit | — |
