# Getting Started

This guide gets a local CDN instance running with Docker Compose.

## Prerequisites

- Docker
- Docker Compose
- Access to ports `911` and `9111`

## Create a Directory

```bash
mkdir cdn
cd cdn
mkdir data # for Flask app
mkdir pb_data # for PocketBase data
mkdir pb_public # for PocketBase public files
```

## Get the Compose File

```bash
curl -o docker-compose.yml https://raw.githubusercontent.com/SzaBee13/cdn/main/docker-compose.yml
```

## Run the Stack

```bash
docker-compose up -d
```

Services:

- CDN app: [localhost:911](http://localhost:911)
- PocketBase: [localhost:9111](http://localhost:9111)
- PocketBase admin UI: [localhost:9111/_/](http://localhost:9111/_/)

## First-Time Setup

1. Open PocketBase admin UI and create an admin account.
2. Create user accounts for people who can upload files.
3. Ensure the `files` collection exists in PocketBase.
4. Log in to the CDN UI and upload a test file.

## Stop and Restart

```bash
docker-compose down
docker-compose up -d
```

## Logs

```bash
docker-compose logs -f
```

## Notes

- Logged out users can only see files marked public.
- Logged in users can see their own files and public files.
- Deleting files is restricted to the owner.
