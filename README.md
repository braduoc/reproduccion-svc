# Reproducción (`reproduccion-svc`) — Spring Boot REST

Microservicio del caso **StreamVerse** (JVY0101). Autoriza reproducción, URL firmada y progreso continue-watching (RF-03/RF-04).

| | |
|---|---|
| **Tipo** | Spring Boot 3 REST API (Java 21) |
| **Base path** | `/api/reproducciones` |
| **Persistencia local** | H2 + JPA |
| **Persistencia prod (objetivo)** | DynamoDB |
| **Eventos publicados** | `ProgresoReproduccion` → analítica, recomendaciones |
| **Documentación** | [`docs/00_Resumen.md`](docs/00_Resumen.md) |

## Requisitos

Java 21, Maven 3.9+, Docker (opcional).

## Inicio rápido

```bash
mvn spring-boot:run
curl http://localhost:8080/api/reproducciones
```

Guías: [`docs/04_Despliegue.md`](docs/04_Despliegue.md) · [`docs/06_Operacion.md`](docs/06_Operacion.md)

## Estado actual vs producción

| Capacidad | Estado |
|---|---|
| CRUD REST | Implementado |
| Llamadas a catálogo/suscripciones + Circuit Breaker | Pendiente |
| Publicación EventBridge | Pendiente |
| DynamoDB / ECS | Documentado |
