<div align="center">

# VIGÍA

**De observaciones aisladas a recorridos posibles.**

Plataforma distribuida que detecta vehículos en cámaras y teléfonos comunitarios,
procesa el video donde se captura y estima trayectorias probables sobre la red vial.

[![ci](https://github.com/cfvizcaino/py_vigia/actions/workflows/ci.yml/badge.svg)](https://github.com/cfvizcaino/py_vigia/actions/workflows/ci.yml)
[![movil](https://github.com/cfvizcaino/py_vigia/actions/workflows/movil.yml/badge.svg)](https://github.com/cfvizcaino/py_vigia/actions/workflows/movil.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-Expo-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)

[**Ver la demo**](https://vigia-5dfe.mexicocentral.cloudapp.azure.com) ·
[Informe final](./InformeFinal.md) ·
[Arquitectura](./docs/architecture/overview.md) ·
[Arranque local](#arranque-local)

<img src="./assets/capturas/ruta.png" alt="Consola de VIGÍA: ruta candidata entre dos cámaras dibujada sobre el mapa de Barranquilla" width="900">

<sub>Captura de la demo pública. Las rutas y puntajes de la demo son ilustrativos.</sub>

</div>

## El problema

Las cámaras de viviendas y comercios funcionan como islas. Reconstruir el recorrido de un vehículo exige pedir y revisar a mano el video de varias, y centralizarlo todo consume red y expone datos personales.

VIGÍA convierte el video en metadatos **en el propio dispositivo**. Ante una consulta autorizada, encadena las detecciones compatibles en espacio y tiempo y propone varias rutas, cada una con un puntaje explicable. **Una ruta es una estimación, no una identificación.**

## Resultados del piloto

Proyecto final de Ingeniería de Sistemas, Universidad del Norte (2026). Cifras medidas hasta el 20 de noviembre; el detalle y sus límites están en el [informe final](./InformeFinal.md#13-validación).

| Qué se midió | Resultado |
|---|---|
| Nodos de captura en la prueba de campo | 14 |
| Ingestión con 50 nodos simulados | p95 de 152 ms, sin pérdidas ni duplicados |
| Corte de red de 5 minutos, con otras fallas | 248 de 248 eventos recibidos una sola vez |
| Detección en un teléfono de gama media | 6,6 análisis por segundo, sin PC |
| Clasificación de color en sitio | 91,6 % de exactitud |
| Recorridos reales reconstruidos completos | 2 de 3 |

**Lo que todavía no resuelve:** en tráfico denso, dos vehículos del mismo color se confunden (recall@1 de 0,286 en el conjunto sintético). Por eso un administrador puede confirmar o descartar cada paso.

## Cómo funciona

![Arquitectura: los nodos edge envían metadatos al backend central, que calcula rutas con OSRM](./assets/diagramas/arquitectura.png)

1. **Detectar en el borde.** Un teléfono Android o un PC con una cámara IP detecta y sigue los vehículos con YOLO.
2. **Enviar metadatos.** Cada nodo publica tipo, color, hora y, si la vista lo permite, placa. Una cola en disco y los envíos idempotentes evitan pérdidas y duplicados.
3. **Encadenar sobre calles reales.** El backend busca secuencias compatibles con los tiempos y distancias que calcula OSRM.
4. **Revisar.** La consola web y la app muestran las rutas candidatas y por qué aparece cada una.

## Tecnologías

| Componente | Tecnologías | Código |
|---|---|---|
| Backend central | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL | [`apps/backend`](./apps/backend) |
| Consola web | Next.js, React, TypeScript, MapLibre | [`apps/web`](./apps/web) |
| App móvil y edge | React Native, Expo, Kotlin, TensorFlow Lite | [`apps/movil-rn`](./apps/movil-rn) |
| Nodo de visión | Python, YOLO, ByteTrack, OpenCV | [`apps/vision`](./apps/vision) |
| Infraestructura | Docker Compose, Caddy, OSRM, Azure, GitHub Actions | [`infra`](./infra) |

`apps/movil` conserva la app anterior en Flutter, reemplazada por `apps/movil-rn`.

<details>
<summary><b>Más capturas</b></summary>

![Página pública de VIGÍA](./assets/capturas/portada.png)
![Resultado de una consulta en la demo](./assets/capturas/consulta.png)

</details>

## Privacidad

- El video permanece en el sitio de captura; al centro no llega una transmisión.
- Los recortes y las placas se conservan 7 días y solo los ven administradores. Las muestras para entrenar modelos se guardan aparte, con su propio plazo.
- Cada cámara tiene su propia credencial, y las consultas y exportaciones quedan auditadas.
- No hay reconocimiento facial ni identificación de personas.

## Arranque local

Necesitas Docker con Compose v2 y OpenSSL.

```bash
git clone https://github.com/cfvizcaino/py_vigia.git
cd py_vigia

# Crea .env con una contraseña propia, sin sobrescribir uno existente
[ -e .env ] || (umask 077 && printf 'VIGIA_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env)

docker compose up -d db
docker compose build backend web
docker compose run --rm backend python -m vigia_backend.migrate upgrade
docker compose run --rm backend python -m vigia_backend.users create --email admin@ejemplo.org --name Admin --role admin
docker compose up -d backend web
```

La consola queda en <http://localhost:3000> y el API en <http://127.0.0.1:8000>.

Para lo demás: [backend](./apps/backend/README.md), [consola web](./apps/web/README.md), [nodo de visión](./apps/vision/README.md), [teléfonos como edges](./docs/operations/phone-edges.md) y [manual de validación](./docs/MANUAL_VALIDACION.md).

## Documentación

| Tema | Documentos |
|---|---|
| Proyecto | [Informe final](./InformeFinal.md) · [Segundo informe](./SegundoInforme.md) · [Primer informe](./PrimerInforme.md) · [Roadmap](./docs/ROADMAP.md) |
| Arquitectura | [Visión general](./docs/architecture/overview.md) · [Modelo de datos](./docs/architecture/data-model.md) · [Arquitectura híbrida](./docs/adr/001-hybrid-edge-architecture.md) · [Backend y rutas](./docs/adr/002-backend-central.md) · [Migración móvil](./docs/adr/003-mobile-react-native-migration.md) |
| Operación | [Azure](./docs/operations/azure.md) · [CI/CD](./docs/operations/ci-cd.md) · [PostgreSQL](./docs/operations/postgres.md) · [OSRM](./docs/operations/osrm-self-hosted.md) · [Credenciales](./docs/operations/device-credentials.md) · [Acceso de personas](./docs/operations/user-access.md) |
| Evidencias | [Carga en Azure](./docs/evidence/benchmark-azure-20261019.md) · [Resiliencia](./docs/evidence/p12-resiliencia-20261008.md) · [Ranking de rutas](./docs/evidence/topk-diversificado-20261102.md) |

## Equipo

| | GitHub |
|---|---|
| Cristian Vizcaíno | [@cfvizcaino](https://github.com/cfvizcaino) |
| Juan Delgado | [@Deelgado](https://github.com/Deelgado) |
| Daniel Castañeda | [@DanielCM21](https://github.com/DanielCM21) |

**Tutores:** Augusto Salazar y Diana Roca.
