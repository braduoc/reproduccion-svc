# Reproducción — Operación y troubleshooting

## Health check

```bash
curl -sf http://localhost:8080/api/reproducciones
```

## Problemas frecuentes

| Síntoma | Causa | Acción |
|---|---|---|
| Lambdas no reciben eventos | Publisher no implementado | Ver doc 05, probar `put-events` manual |
| Falta `genero` en evento | No enriquecido desde catálogo | Llamar ms-catalogo antes de publicar |
| Reproducción sin validar suscripción | Integración pendiente | Implementar cache-aside ElastiCache |
| 503 hacia catálogo | Circuit Breaker pendiente | Resilience4j + fallback |

## Dependencias

| Servicio | Uso |
|---|---|
| ms-catalogo | Metadata y derechos |
| ms-suscripciones | Estado activo |
| EventBridge | Fan-out async |

## Seguridad

- URLs firmadas de contenido (CloudFront signed URLs) — pendiente
- No bloquear respuesta HTTP esperando EventBridge (fire-and-forget async)
