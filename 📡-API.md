# API Overview

Base URL: `/api/v1`

All write operations require API key.

# Endpoints

| Method | Route | Auth | Description |
|--------|------|------|-------------|
| GET | /| No | Info |
| GET | /health | No | Health check |
| GET | /banlist | No | Get banlist |
| POST | /ban | API key | Add player |
| DELETE | /ban/{name} | API key | Remove player |
| POST | /banlist/import | API key | Bulk import |

# Examples

## Add ban

```json
{
  "faceit_name": "Watashi",
  "reason": "Toxic",
  "author": "John Doe"
}
```