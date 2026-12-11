# API Reference

All endpoints are on `https://googleadsagent.ai`. The code is in [functions/api/argus.js](https://github.com/itallstartedwithaidea/argus/blob/main/functions/api/argus.js).

## Public Endpoints

| Method | Endpoint | Action | Description |
|--------|----------|--------|-------------|
| POST | `/api/argus?action=submit` | submit | Submit URL or private content for analysis |
| POST | `/api/argus?action=dispute` | dispute | File a dispute with evidence |
| POST | `/api/argus?action=upload` | upload | Upload evidence files to R2 |
| GET | `/api/argus?action=submission&id=X` | submission | Get published submission |
| GET | `/api/argus?action=published` | published | List all published reports |
| GET | `/api/argus-sitemap` | — | Dynamic XML sitemap |

## Admin Endpoints

These need a signed-in admin session.

| Method | Endpoint | Action | Description |
|--------|----------|--------|-------------|
| POST | `/api/argus?action=analyze` | analyze | Run Claude analysis on submission |
| POST | `/api/argus?action=approve` | approve | Publish with SEO slug + email |
| POST | `/api/argus?action=reject` | reject | Reject submission |
| POST | `/api/argus?action=dispute_resolve` | dispute_resolve | Resolve dispute + notify claimant |
| GET | `/api/argus?action=queue` | queue | Get all submissions |
| GET | `/api/argus?action=disputes` | disputes | Get all disputes |
| GET | `/api/argus?action=stats` | stats | Analytics data (charts, grouping) |
