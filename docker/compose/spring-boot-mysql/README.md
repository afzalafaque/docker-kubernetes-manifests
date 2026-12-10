# Spring Boot + MySQL with Docker Compose

This Compose example is based on the training handout's application-plus-MySQL topology. It uses a named volume for persistent database data, environment variables for credentials, a health check and a Compose network.

## Before starting

1. Build or obtain your Spring Boot image and tag it `spring-boot-mysql-app:local`.
2. Copy `.env.example` to `.env` and replace the placeholders with private values.
3. Confirm the app reads `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`. Adjust the variable names if your application uses different configuration.

```bash
cp .env.example .env
# Edit .env with local values
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

`docker compose down` keeps the named volume. To deliberately remove database data as well, use `docker compose down -v` only after taking a backup and confirming that deletion is intended.
