# Deployment

This project is designed to run with Docker Compose.

## Production Checklist

1. Use pinned image tags instead of `latest` where possible.
2. Keep `pb_data` on persistent storage.
3. Back up PocketBase data regularly.
4. Use HTTPS and a reverse proxy (for example Nginx, Traefik, or Caddy).
5. Restrict CORS to trusted origins.

## Standard Deploy

```bash
docker-compose pull
docker-compose up -d
```

## Verify Health

- PocketBase health endpoint:
  - `http://localhost:9111/api/health`
- CDN app endpoint:
  - `http://localhost:911`

## Updating

```bash
docker-compose pull
docker-compose up -d
```

Then validate:

- Login works
- Upload works
- Delete ownership checks still work
- Token-based private URL access works

## Rollback Strategy

- Keep previous image tags available.
- Restore `pb_data` from backup if schema or data corruption occurs.
