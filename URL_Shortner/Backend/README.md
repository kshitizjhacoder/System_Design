# Backend

This folder is for the backend system design and implementation notes of the URL Shortener service.

## Scope

The backend is responsible for:
- creating short URLs
- redirecting short URLs to original URLs
- validating incoming requests
- managing expiration and active status
- storing mappings in PostgreSQL
- using Redis for fast lookup
- exposing analytics and management APIs

## Recommended Stack

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- PostgreSQL
- Redis
- Spring Validation
- Spring Actuator

## Suggested Modules

- `controller`
- `service`
- `repository`
- `entity`
- `dto`
- `config`
- `exception`
- `util`

## Key APIs

- `POST /api/v1/urls`
- `GET /{shortCode}`
- `GET /api/v1/urls/{shortCode}`
- `DELETE /api/v1/urls/{shortCode}`
- `GET /api/v1/urls/{shortCode}/stats`

## Main Responsibilities

- implement Base62 short-code generation
- persist URL mappings
- check Redis before PostgreSQL on redirect
- handle cache population and eviction
- track click count
- support health checks and observability

## Notes

Use PostgreSQL as the source of truth and Redis as the cache layer. Keep the redirect path lightweight for low latency and horizontal scaling.
