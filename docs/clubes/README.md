# Clubes/Pistas · decisiones de diseño

> **Pareja dueña:** P2 · Ángel Manuel Ferrer Álvarez y Miguel Regidor García
>
> Esta carpeta la mantiene solo la pareja dueña. Lo que se decida aquí **prevalece** sobre la propuesta inicial de [CLAUDE.md](https://github.com/PadelCloud/frontend/blob/main/CLAUDE.md#p2--clubespistas).

## 1. Propuesta inicial

Punto de partida: [CLAUDE.md](https://github.com/PadelCloud/frontend/blob/main/CLAUDE.md#p2--clubespistas). Resume aquí lo que se acepta tal cual y lo que se quiere cambiar.

## 2. Decisiones tomadas

| Fecha | Decisión | Alternativas consideradas | Motivo |
|---|---|---|---|
| 2026-12-06 | `Club` incluye en las respuestas `plan`, `destacado` y `resumenPistas { total, exteriores, precioDesde }`; con `?cerca=` además `distanciaKm`. Acepta `?q=` para buscar por nombre o dirección | Que el frontend pida las pistas de cada club | El listado se pinta con una sola petición y el plan sirve para los toggles de los jugadores (lluvia, destacado) |
| 2026-12-06 | `horario`: lista de franjas `{ dias: [1..7], apertura: "HH:MM", cierre: "HH:MM" }` (1 = lunes) | Un texto libre | Validable y reutilizable (Jugadores usa franjas para la disponibilidad) |
| 2026-12-06 | Fotos como `fotos: [{ id, url }]`. `POST /clubes/{id}/fotos { contentType, nombre }` → `201 { id, url, uploadUrl }` (URL prefirmada de S3, el navegador sube el fichero con `PUT`) y `DELETE /clubes/{id}/fotos/{fotoId}` → `204`. Límite `maxFotos` → `403 PLAN_LIMIT_EXCEEDED` | Subir la foto a través del servicio | El fichero no pasa por nuestro backend; S3 con URL prefirmada es la API externa (d) |
| 2026-12-06 | Suscripción: `GET/PUT /clubes/{id}/suscripcion` con `{ plan, addOns: { packPistas, packReservas }, cambioPendiente: { plan, addOns, efectivoEn } \| null }`. Subir o añadir packs se aplica ya; bajar o quitar, `cambioPendiente` para el día 1 del mes siguiente | Aplicar siempre al momento | Lo que dice pricing.md §5 |
| 2026-12-06 | Nombres de los add-ons en SPACE: `packPistas` y `packReservas` | — | pricing.md no los fijaba; se pasan a `infra/pricing/` al montar SPACE |

## 3. Desarrollo final

Qué se ha implementado al final (endpoints, modelos, eventos, características avanzadas), con enlaces al código.

**Frontend (avanzada (a))** en [PadelCloud/frontend · src/features/clubes/](https://github.com/PadelCloud/frontend/tree/main/src/features/clubes):

| Ruta | Pantalla | API |
|---|---|---|
| `/clubes` | Clubes (con «Cerca de mí» usa la geolocalización del navegador) y mapa | `GET /clubes?cerca=&q=` |
| `/clubes/:id` | Ficha pública: horario, fotos y pistas | `GET /clubes/{id}`, `GET /clubes/{id}/pistas` |
| `/club` | Panel del admin: uso de pistas y fotos, lo que incluye el plan, datos del club | `GET/PUT /clubes/{id}`, `GET /clubes/{id}/suscripcion` |
| `/club/pistas` | Alta, edición y borrado de pistas; subida y borrado de fotos | `/clubes/{id}/pistas`, `/clubes/{id}/fotos` |
| `/club/suscripcion` | Planes, cambio de plan y packs | `PUT /clubes/{id}/suscripcion` |
| `/club/alta` | Alta del club de un admin sin `clubId` | `POST /clubes` |

Datos de prueba para trabajar sin backend: [mocks.js](https://github.com/PadelCloud/frontend/blob/main/src/features/clubes/mocks.js) (imita códigos de estado, límites del plan y `409 PLAN_DOWNGRADE_CONFLICT`).

## 4. Cambios en contratos compartidos

Cambios que afectan a otras parejas (API, eventos, pricing): qué cambia, con quién se acordó y cuándo. Recuerda actualizar también CLAUDE.md.

- **Pendiente de avisar:** los campos nuevos de `Club` (`plan`, `destacado`, `resumenPistas`, `distanciaKm`) y los endpoints de fotos solo añaden cosas; no cambian lo que consume Reservas (`GET /clubes/{clubId}/pistas/{pistaId}` y eventos `pista.*`).
