# CDN Wiki

Simple CDN is a small file hosting app with PocketBase authentication, optional public files, and token-based private file access.

## Start Here

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [API and Authentication](API-and-Authentication)
- [Deployment](Deployment)
- [Troubleshooting](Troubleshooting)

## What This Project Does

- User login via PocketBase
- File upload and deletion in the web UI
- Public and private file visibility
- API token support for private file access
- Docker-first runtime with `pocketbase` and `cdn` services

## Architecture Overview

1. Browser UI uses PocketBase JavaScript SDK.
2. UI connects to `/_/` on the same host.
3. Flask reverse-proxies `/_/` requests to PocketBase.
4. PocketBase stores auth state and file metadata.
5. Docker Compose runs both services together.

## Quick Links

- Repository README: ../README.md
- Token guide: ../API_TOKEN_GUIDE.md
- Changelog pages: ../CHANGELOG/

## License

This project is licensed under the MIT License. See [LICENSE](https://github.com/SzaBee13/cdn?tab=MIT-1-ov-file) for details.
