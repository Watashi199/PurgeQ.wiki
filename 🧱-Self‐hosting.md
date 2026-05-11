# Docker Setup

```bash
docker compose up -d --build
```

# Environment

Required variables:

- API_KEY
- DATABASE_URL (default to localhost:5432)
- REDIS_URL (default to localhost:6379)

# Reverse Proxy Setup

Serve frontend with static root and API proxy if needed. Automatic HTTPS recommended via Let's Encrypt.