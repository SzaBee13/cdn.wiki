# API and Authentication

The frontend authenticates against PocketBase and stores the session token in the PocketBase auth store.

## Login Flow

1. User submits email and password.
2. Frontend calls `pb.collection('users').authWithPassword(...)`.
3. Token is stored in the auth store.
4. UI switches to authenticated mode.

## File Visibility

- Public files: visible to everyone.
- Private files: visible to the owner when authenticated.

## Private File Access Methods

### Query Token

Append `?token=YOUR_TOKEN` to the file URL.

### Authorization Header

Send the token as the `Authorization` header.

## Token Lifecycle

- Issued at login
- Cleared on logout
- Refreshed on demand for some operations (for example delete retry)

## API Token Safety

- Do not commit tokens to source control.
- Use HTTPS in production.
- Treat copied URLs with embedded token as sensitive.

For detailed examples, see `API_TOKEN_GUIDE.md` in the repository root.
