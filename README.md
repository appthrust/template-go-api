# Go API + PostgreSQL

AppThrust application template. The container listens on port 8080.

## Local Docker check

```bash
docker build -t template-go-api:local .
docker run --rm -p 8080:8080 template-go-api:local
```

## Health check

`GET /healthz` returns `200 ok` (`text/plain`) without authentication or a database.
It remains available when `DATABASE_URL` is unset for the deployment smoke check.
