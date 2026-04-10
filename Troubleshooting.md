# Troubleshooting

## PocketBase Is Unreachable

Symptoms:

- Login fails
- File list does not load
- Reverse proxy errors from `/_/`

Checks:

1. `docker-compose ps`
2. `docker-compose logs pocketbase`
3. Open `http://localhost:9111/api/health`

## Upload Fails

Checks:

1. Confirm user is logged in.
2. Check PocketBase collection permissions.
3. Inspect browser console and network response.
4. Confirm file fields and validation in PocketBase schema.

## Delete Fails

Checks:

1. Only file owner can delete.
2. Session may be stale; relogin and retry.
3. Review API response details in browser dev tools.

## Token URL Does Not Work

Checks:

1. Token is not expired.
2. URL includes `?token=...` exactly once.
3. File is private and owned by token user.
4. Request goes to the correct host and path.

## Containers Start But UI Is Broken

Checks:

1. Confirm static assets are mounted correctly.
2. Ensure PocketBase SDK script loads in the browser.
3. Verify reverse proxy route `/_/` is reachable.

## Useful Commands

```bash
docker-compose ps
docker-compose logs -f
docker-compose restart cdn
docker-compose restart pocketbase
```
