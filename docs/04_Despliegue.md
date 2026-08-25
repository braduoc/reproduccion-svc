# Reproducción — Despliegue y operación

## Requisitos

Java 21, Maven 3.9+, Docker (opcional).

## Ejecución local

```bash
mvn spring-boot:run
```

| Recurso | URL |
|---|---|
| API | http://localhost:8080/api/reproducciones |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |

## Docker

```bash
docker build -t duoc/jv0101-streamverse-reproduccion:1.0.0 .
docker run -p 8080:8080 duoc/jv0101-streamverse-reproduccion:1.0.0
docker compose up --build
```

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `PORT` | `8080` | Puerto HTTP |
| `CATALOGO_URL` | — | Base URL ms-catalogo (futuro Circuit Breaker) |
| `SUSCRIPCIONES_URL` | — | Base URL ms-suscripciones |
| `EVENT_BUS_NAME` | `default` | EventBridge (futuro publisher) |

## Despliegue AWS (objetivo)

| Componente | AWS |
|---|---|
| Compute | ECS Fargate |
| BD | DynamoDB |
| Cache | ElastiCache (estado suscripción) |
| Eventos | EventBridge fan-out |

Health check: `GET /api/reproducciones` → 200.

## Validación post-deploy

```bash
curl -sf http://HOST:8080/api/reproducciones
```

## Publicación eventos

Ver [`05_Contrato_Evento.md`](05_Contrato_Evento.md).

Runbook: [`06_Operacion.md`](06_Operacion.md).
