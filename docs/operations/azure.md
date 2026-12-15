# Servidor central en Azure (piloto)

Desde el 10/10/2026 el centro del piloto corre en Azure for Students. Edges, app móvil y consola se conectan a él; ya no hace falta correr un backend por persona.

**URL:** <https://vigia-5dfe.mexicocentral.cloudapp.azure.com>

| Ruta | Destino |
|---|---|
| `/` | Consola web (inicio de sesión) |
| `/api/v1/*` | API: app móvil y edges (ingestión con token de dispositivo) |
| `/health` | Salud del backend |

## Infraestructura

| Elemento | Valor |
|---|---|
| Suscripción | Azure for Students |
| Región | México Central. La política de la suscripción solo permite México Central, Brazil South, Canada Central y West US 3; se eligió la más cercana a Barranquilla, que además deja los datos en Latinoamérica. |
| Grupo de recursos | `vigia-rg` |
| Máquina | `vigia-central`, Standard_B2ats_v2 (2 vCPU AMD, 1 GB RAM + 2 GB swap), Ubuntu 24.04 LTS, SSD estándar de 30 GB |
| Costo | La VM entra en las 750 h/mes gratuitas del plan de estudiante; la IP pública estática y el disco se pagan con el crédito (unos 6 USD al mes, a confirmar en *Cost Management*). |
| Firewall (NSG) | 80 y 443 abiertos; 22 solo desde la IP del administrador. Postgres, OSRM, backend y consola no se exponen. |
| HTTPS | Caddy con certificado automático de Let's Encrypt (renovación automática) |
| SSH | Usuario `vigia`, solo llave (`~/.ssh/vigia_azure`); contraseñas desactivadas |

El servidor no compila: las imágenes se construyen en el PC y se suben. YOLO no corre en la nube; la detección sigue en los edges y al servidor solo llegan metadatos.

## Desplegar o actualizar

**El código se despliega solo.** Cada merge a `main` pasa por CI, que publica las imágenes en GHCR. En unos 2 minutos el servidor las toma, migra y reinicia, y vuelve atrás si algo falla. Detalles en [ci-cd.md](ci-cd.md).

```bash
H=vigia-5dfe.mexicocentral.cloudapp.azure.com
bash infra/azure/deploy.sh $H deploys                     # últimos despliegues
bash infra/azure/deploy.sh $H status
```

La infraestructura (compose, Caddyfile, grafo OSRM, scripts) se cambia a mano, a propósito:

```bash
bash infra/azure/deploy.sh $H sync                        # compose, Caddyfile, OSRM, respaldos, autodeploy
bash infra/azure/deploy.sh $H up                          # migrar y reiniciar
```

La primera vez, `bootstrap` instala Docker y swap, y `autodeploy` instala el timer. `up` crea el `.env` del servidor con una contraseña de base generada allá mismo, que no sale de la máquina.

## Edges

Los nodos de visión publican con `VIGIA_CENTRAL_API_URL=https://vigia-5dfe.mexicocentral.cloudapp.azure.com` y su token de dispositivo. Para dar de alta uno nuevo: **App → Cámaras → Agregar edge** y luego, en el PC del nodo:

```bash
bash infra/edges/install-node-token.sh CEL-02 8082 https://vigia-5dfe.mexicocentral.cloudapp.azure.com
```

## App móvil

En la app: ícono de enlace → `https://vigia-5dfe.mexicocentral.cloudapp.azure.com` → **Guardar**. Funciona con datos móviles o cualquier Wi-Fi, sin cable ni `adb reverse`.

La página de descarga es `/app`, parte de la consola: lee la versión, el tamaño y el SHA-256 de `GET /api/v1/app/version` cada 5 minutos, así que un APK nuevo aparece sin tocar la página. `deploy.sh apk` sigue subiendo el APK, `app-version.json` (ahora con `size_bytes`) y el ícono a `/descargas/`. Caddy redirige `/descargar` y `/descargas/` a `/app`; ese cambio del Caddyfile se aplica con `deploy.sh $H sync`. Las capturas reales de la app van en `apps/web/public/app/capturas/` (`operador`, `edge` y `camara`, en `.webp` o `.png`).

## Recortes de vehículos

Contenedor privado de Azure Blob con borrado a los 7 días; solo los ve un admin. Puesta en marcha y decisiones en [recortes.md](recortes.md).

## Respaldos

Cron del usuario `vigia` en el servidor:

- 02:30 (hora de Colombia), diario: `pg_dump` a `/opt/vigia/backups`, 14 copias.
- Domingos: prueba de restauración en una base temporal.
- Registro en `/opt/vigia/backups/backup.log`.

Los respaldos están en el mismo disco de la VM: copiarlos periódicamente fuera de Azure.

## Si cambia tu IP (SSH bloqueado)

```bash
az network nsg rule update -g vigia-rg --nsg-name vigia-centralNSG -n ssh-solo-admin --source-address-prefixes "$(curl -s https://api.ipify.org)/32"
```

## Límite por IP y cabeceras de seguridad

Caddy usa una imagen propia (`infra/caddy`, publicada por CI como `vigia-caddy`) con el plugin `caddy-ratelimit`. Por IP: 10 intentos de inicio de sesión por minuto (API y consola juntas) y 1 200 peticiones por minuto al resto de `/api/*`. La ingestión (`/api/v1/ingest/*`) no tiene límite, porque los edges de una sede comparten IP y el backend ya descarta carga con 503. Un exceso responde `429` con `Retry-After`. La consola envía su Content-Security-Policy desde Next.js.

Para instalarla, una vez y **después** de que CI publique `vigia-caddy` desde `main`:

```bash
bash infra/azure/deploy.sh $H sync && bash infra/azure/deploy.sh $H up
```

Si `docker compose pull caddy` responde `unauthorized`, el paquete quedó privado: hazlo público en GitHub → Packages → `vigia-caddy` → *Package settings*.

## Pendiente

- Aprobación de los tutores sobre el alojamiento de datos fuera de Colombia (Ley 1581).
- Tras un cambio en `compose.yaml` (por ejemplo `WEB_CONCURRENCY`): `deploy.sh $H sync` y `deploy.sh $H up`; no es automático.
- Si crece el uso, cambiar el tamaño de la VM (por ejemplo, B2als v2 con 4 GB) sin perder el disco.

## Base de datos con DBeaver por túnel SSH

Crea una conexión **PostgreSQL** y configura estos campos:

| Pestaña | Campo | Valor |
|---|---|---|
| Principal | Host / puerto | `127.0.0.1` / `5432` |
| Principal | Base de datos / usuario | `vigia` / `vigia` |
| Principal | Contraseña | `VIGIA_DB_PASSWORD` del archivo `/opt/vigia/.env` **del servidor** |
| SSH | Usar túnel SSH | Activado |
| SSH | Host / puerto | `vigia-5dfe.mexicocentral.cloudapp.azure.com` / `22` |
| SSH | Usuario | `vigia` |
| SSH | Autenticación | Llave pública; selecciona tu archivo de llave privada autorizado (en el equipo del proyecto: `~/.ssh/vigia_azure`) |

El administrador puede consultar la contraseña dentro de una sesión SSH en la VM. Es distinta de las credenciales de personas de VIGIA y se genera durante el despliegue; no uses el `.env` local. En esta configuración, el transporte hasta la VM se cifra con SSH y no se configura SSL adicional en PostgreSQL. Prueba el túnel y luego la conexión. No hace falta abrir el puerto 5432 en el firewall de Azure. Si cambia tu IP pública, sigue la [guía para restablecer el acceso SSH](#si-cambia-tu-ip-ssh-bloqueado).
