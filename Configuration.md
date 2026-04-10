# Configuration

This page describes runtime configuration for the CDN app.

## Docker Compose Services

- `pocketbase` on port `9111`
- `cdn` on port `911`

Main mounts:

- `./pb_data:/pb_data`
- `./pb_public:/pb_public`
- `./data:/app/data`
- `./static:/app/static`
- `./templates:/app/templates`

## Environment Variables

`server.py` reads:

- `POCKETBASE_URL` (default: `http://pocketbase:8090`)

Set example in Compose:

```yaml
services:
  cdn:
    environment:
      - POCKETBASE_URL=http://pocketbase:8090
```

## CORS Behavior

Current Flask CORS setup allows:

- Broad access on most routes (`/*`)
- Explicit LAN origin for `/upload` and `/delete`

If deployment hostnames differ, adjust CORS in `server.py`.

## File Rules

- Uploaded names are sanitized before save.
- Allowed extensions in Flask legacy upload route:
  - `txt`, `jpg`, `png`, `pdf`, `zip`, `mp4`, `mp3`

Note: Primary upload flow in the current UI uses PocketBase directly.
