# Reproducción — Contrato de eventos (publicador)

Publica progreso de reproducción. Consumidores: `analitica-svc`, `recomendaciones-svc`.

## Evento: ProgresoReproduccion

| Campo envelope | Valor |
|---|---|
| `Source` | `streamverse.reproduccion` |
| `DetailType` | `ProgresoReproduccion` |

### Detail

| Campo | Tipo | Obligatorio |
|---|---|---|
| `usuarioId` | Long | Sí |
| `contenidoId` | Long | Sí |
| `genero` | String | No (requerido por recomendaciones/analítica) |
| `estado` | String | No (`en_progreso` \| `completado`) |
| `progresoSegundos` | Integer | No |

### Ejemplo

[`events/put-events-progreso-reproduccion.json`](../events/put-events-progreso-reproduccion.json)

```bash
aws events put-events --entries file://events/put-events-progreso-reproduccion.json
```

## Cuándo publicar

- Tras `PUT /api/reproducciones/{id}` que actualice progreso, o
- Endpoint dedicado de heartbeat de reproducción (futuro).

## Mapeo desde entidad

La entidad `Reproduccion` no incluye `genero`; en producción obtenerlo de `ms-catalogo` antes de publicar.

## Estado en código

**Pendiente:** `EventBridgeClient` en `ReproduccionService`.

## Consumidores

- `analitica-svc` — data lake
- `recomendaciones-svc` — afinidad de géneros
