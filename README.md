# Despliegue de InvenTree con Docker Compose

Este directorio contiene una configuración de producción de InvenTree basada en Docker Compose. Incluye PostgreSQL, Redis, el servidor web y worker de InvenTree, y Caddy como proxy inverso y servidor de archivos estáticos.

## Requisitos

- Docker Engine y Docker Compose v2 (`docker compose`).
- Puertos disponibles en el host: HTTP `80` y HTTPS `443` (si se usa la configuración de Caddy incluida).
- Espacio persistente para los datos de InvenTree y PostgreSQL, configurado mediante `INVENTREE_EXT_VOLUME`.

## Preparar la configuración

Ejecuta los comandos desde este directorio, donde está `compose.yaml`.

1. Crea los archivos locales de configuración a partir de los ejemplos:

   ```sh
   cp .env.example .env
   cp compose.override.example.yaml compose.override.yaml # si publicas detrás de proxy
   ```

   En PowerShell puedes usar `Copy-Item .env.example .env` y `Copy-Item compose.override.example.yaml compose.override.yaml`.

2. Edita `.env` antes de iniciar el despliegue:
   - Cambia `INVENTREE_DB_PASSWORD` por credenciales propias y robustas. Son credenciales de PostgreSQL, no las del usuario de InvenTree.
   - Configura `INVENTREE_SITE_URL` con la URL que utilizarán los usuarios. Para acceso local, el ejemplo usa `http://localhost`; para acceso desde la red, indica el nombre DNS o la dirección del servidor.
   - Revisa `INVENTREE_EXT_VOLUME`. Por defecto es `./inventree-data`, un directorio persistente junto al proyecto.


## Inicialización y arranque

Inicializa la base de datos y aplica las migraciones:

```sh
docker compose run --rm inventree-server invoke update
```

Crea la cuenta administradora interactiva:

```sh
docker compose run --rm inventree-server invoke superuser
```

A continuación, descarga las imágenes y arranca los servicios en segundo plano:

```sh
docker compose up --pull always -d
```

Abre la URL definida en `INVENTREE_SITE_URL`. Para revisar el estado de los servicios:

```sh
docker compose ps
```

La configuración define comprobaciones de salud y dependencias de inicio para la base de datos, Redis, servidor, worker y proxy. Espera a que estén saludables antes de dar por completado el arranque.

## HTTPS y acceso desde la red

El `Caddyfile` incluido permite que Caddy gestione HTTPS automáticamente cuando `INVENTREE_SITE_URL` usa un dominio público con HTTPS. Para obtener certificados automáticamente, el servidor debe ser accesible desde Internet por los puertos estándar `80` y `443`, y el DNS del dominio debe apuntar al servidor.

Para uso local o en una LAN, configura `INVENTREE_SITE_URL` con una dirección alcanzable por los clientes. Si otro proxy inverso ya termina TLS, configura ese proxy y revisa la integración descrita en la documentación de InvenTree; no asumas que el flujo automático de certificados de Caddy funcionará detrás de otro proxy.

## Datos persistentes

`INVENTREE_EXT_VOLUME` se monta en los servicios y contiene los datos persistentes. En la configuración predeterminada, el directorio `inventree-data/` incluye los datos de PostgreSQL y los archivos de InvenTree, como medios, archivos estáticos y datos de Caddy. Haz copias de seguridad periódicas de los datos y verifica que puedas restaurarlas.

No elimines `inventree-data/` al detener o actualizar los contenedores: contiene el estado de la instalación. `docker compose down` detiene y elimina los contenedores del proyecto, pero conserva ese directorio.

## Actualizar InvenTree

Antes de actualizar, realiza una copia de seguridad de los datos. Después, ejecuta:

```sh
docker compose down
docker compose pull
docker compose run --rm inventree-server invoke update
docker compose up --pull always -d
```

La versión de InvenTree se controla con `INVENTREE_TAG` en `.env` (por defecto, `stable`). Para fijar una versión concreta, cambia ese valor y consulta las notas y requisitos de actualización de la versión correspondiente. Si usas una versión anterior a 1.0.0, sigue primero la guía oficial de actualización desde versiones anteriores a 1.0.0.

## Logs y diagnóstico inicial

Ver el estado y los logs:

```sh
docker compose ps
docker compose logs -f
```

Ver los logs de un servicio concreto:

```sh
docker compose logs -f inventree-server
```

También puedes sustituir `inventree-server` por `inventree-db`, `inventree-cache`, `inventree-worker` o `inventree-proxy`. Si un contenedor no llega a estar saludable, consulta primero sus logs y comprueba que `.env`, `Caddyfile` y el directorio persistente estén correctamente preparados.

## Configuración del proyecto

- `compose.yaml`: definición de servicios, volúmenes, puertos y comprobaciones de salud.
- `.env.example`: plantilla de variables de entorno; la configuración activa se lee de `.env`.
- `Caddyfile`: configuración del proxy Caddy usado por el servicio `inventree-proxy`.
- `compose.override.example.yaml`: ejemplo opcional para conectar el proxy a una red externa; cópialo como `compose.override.yaml` y adapta la red antes de usarlo.

<details>
<summary><code>compose.yaml</code></summary>

```yaml
# Docker compose recipe for a production-ready InvenTree setup, with the following containers:
# - PostgreSQL as the database backend
# - gunicorn as the InvenTree web server
# - django-q as the InvenTree background worker process
# - Caddy as a reverse proxy
# - redis as the cache manager (optional, enabled by default)

# ---------------------
# READ BEFORE STARTING!
# ---------------------

# -----------------------------
# Setting environment variables
# -----------------------------
# Shared environment variables should be stored in the .env file
# Changes made to this file are reflected across all containers!
#
# IMPORTANT NOTE:
# You should not have to change *anything* within this docker-compose.yml file!
# Instead, make any changes in the .env file!

# ------------------------
# InvenTree Image Versions
# ------------------------
# By default, this docker-compose script targets the STABLE version of InvenTree,
# image: inventree/inventree:stable
#
# To run the LATEST (development) version of InvenTree,
# change the INVENTREE_TAG variable (in the .env file) to "latest"
#
# Alternatively, you could target a specific tagged release version with (for example):
# INVENTREE_TAG=0.7.5
#

# ----------------------------
# Docker compose customization
# ----------------------------
# If you wish to customize the docker-compose script, you should only do so if you understand the stack!
# Do not expect support for customizations that are not part of the standard InvenTree setup!

services:
    # Database service
    # Use PostgreSQL as the database backend
    inventree-db:
        image: postgres:17
        container_name: inventree-db
        expose:
            - ${INVENTREE_DB_PORT:-5432}/tcp
        environment:
            - PGDATA=/var/lib/postgresql/data/pgdb
            - POSTGRES_USER=${INVENTREE_DB_USER:?You must provide the 'INVENTREE_DB_USER' variable in the .env file}
            - POSTGRES_PASSWORD=${INVENTREE_DB_PASSWORD:?You must provide the 'INVENTREE_DB_PASSWORD' variable in the .env file}
            - POSTGRES_DB=${INVENTREE_DB_NAME:?You must provide the 'INVENTREE_DB_NAME' variable in the .env file}
        volumes:
            # Map 'data' volume such that postgres database is stored externally
            - ${INVENTREE_EXT_VOLUME:?You must specify the 'INVENTREE_EXT_VOLUME' variable in the .env file!}:/var/lib/postgresql/data/:z
        healthcheck:
            test: ['CMD-SHELL', 'pg_isready -U "$${POSTGRES_USER}" -d "$${POSTGRES_DB}"']
            interval: 15s
            timeout: 5s
            retries: 10
            start_period: 20s
        restart: unless-stopped

    # redis acts as database cache manager
    inventree-cache:
        image: redis:7-alpine
        container_name: inventree-cache
        # Disable disk persistence to avoid permission errors on Windows bind mounts.
        # The /data volume is retained for layout consistency (#11100); cache data is ephemeral.
        command: redis-server --save "" --appendonly no
        env_file:
            - .env
        expose:
            - ${INVENTREE_CACHE_PORT:-6379}
        volumes:
            - ${INVENTREE_EXT_VOLUME}/redis:/data
        healthcheck:
            test: ['CMD', 'redis-cli', 'ping']
            interval: 15s
            timeout: 5s
            retries: 10
            start_period: 10s
        restart: always

    # InvenTree web server service
    # Uses gunicorn as the web server
    inventree-server:
        # If you wish to specify a particular InvenTree version, do so here
        image: inventree/inventree:${INVENTREE_TAG:-stable}
        container_name: inventree-server
        # Only change this port if you understand the stack.
        expose:
            - ${INVENTREE_WEB_PORT:-8000}
        depends_on:
            inventree-db:
                condition: service_healthy
            inventree-cache:
                condition: service_healthy
        env_file:
            - .env
        environment:
          INVENTREE_SERVER: http://inventree-server:${INVENTREE_WEB_PORT}
        volumes:
            # Data volume must map to /home/inventree/data
            - ${INVENTREE_EXT_VOLUME}:/home/inventree/data:z
        healthcheck:
            test:
                [
                    'CMD-SHELL',
                    'invoke server-health --address "http://localhost:$${INVENTREE_WEB_PORT:-8000}"',
                ]
            interval: 20s
            timeout: 5s
            retries: 10
            start_period: 60s
        restart: unless-stopped

    # Background worker process handles long-running or periodic tasks
    inventree-worker:
        # If you wish to specify a particular InvenTree version, do so here
        image: inventree/inventree:${INVENTREE_TAG:-stable}
        container_name: inventree-worker
        command: invoke worker
        depends_on:
            inventree-server:
                condition: service_healthy
        env_file:
            - .env
        volumes:
            # Data volume must map to /home/inventree/data
            - ${INVENTREE_EXT_VOLUME}:/home/inventree/data:z
        healthcheck:
            test: ['CMD-SHELL', 'invoke worker-health']
            interval: 60s
            timeout: 10s
            retries: 3
            start_period: 180s
        restart: unless-stopped

    # caddy acts as reverse proxy and static file server
    # You can adjust the ports that the proxy listens on via the .env file
    # https://hub.docker.com/_/caddy
    inventree-proxy:
        container_name: inventree-proxy
        image: caddy:alpine
        restart: always
        depends_on:
            inventree-server:
                condition: service_healthy
            inventree-worker:
                condition: service_healthy
        ports:
            - ${INVENTREE_HTTP_PORT:-80}:80
            - ${INVENTREE_HTTPS_PORT:-443}:443
        env_file:
            - .env
        healthcheck:
            test: ['CMD', 'wget', '--spider', '-q', 'http://127.0.0.1:9090/api/system/health/']
            interval: 20s
            timeout: 5s
            retries: 10
            start_period: 20s
        volumes:
            - ./Caddyfile:/etc/caddy/Caddyfile:ro,z
            - ${INVENTREE_EXT_VOLUME}/static:/var/www/static:z
            - ${INVENTREE_EXT_VOLUME}/media:/var/www/media:z
            - ${INVENTREE_EXT_VOLUME}:/var/log:z
            - ${INVENTREE_EXT_VOLUME}:/data:z
            - ${INVENTREE_EXT_VOLUME}:/config:z
```

</details>

<details>
<summary><code>.env.example</code></summary>

```dotenv
# InvenTree environment variables for docker compose deployment
# For a full list of the available configuration options, refer to the InvenTree documentation:
# https://docs.inventree.org/en/stable/start/config/

# Specify the name of the docker-compose project
COMPOSE_PROJECT_NAME=inventree

# InvenTree version tag (e.g. 'stable' / 'latest' / 'x.x.x')
INVENTREE_TAG=stable

# InvenTree server URL - update this to match your server URL
# Local: http://localhost or http://inventree.localhost (requires hosts entry)
# LAN:   http://192.168.133.37
INVENTREE_SITE_URL="http://localhost"
#INVENTREE_SITE_URL="http://inventree.localhost"
#INVENTREE_SITE_URL="https://inventree.my-domain.com"  # Or a public domain name (which you control)

# Port that the InvenTree server listens on *inside* the container - do not change unless you know what you are doing
INVENTREE_WEB_PORT=8000

# Ports that the proxy (Caddy) publishes on the *host* - change these to serve InvenTree on a non-standard port
#INVENTREE_HTTP_PORT=80
#INVENTREE_HTTPS_PORT=443

# InvenTree proxy forwarding settings
INVENTREE_USE_X_FORWARDED_HOST=True
INVENTREE_USE_X_FORWARDED_PORT=True
INVENTREE_USE_X_FORWARDED_PROTO=True

# Specify the location of the external data volume
# By default, placed in local directory 'inventree-data'
INVENTREE_EXT_VOLUME=./inventree-data

# Ensure debug is false for a production setup
INVENTREE_LOG_LEVEL=WARNING

# Enable custom plugins?
INVENTREE_PLUGINS_ENABLED=True

# Run database migrations automatically?
# Note: This does not negate the need to run "invoke update"
INVENTREE_AUTO_UPDATE=True

# InvenTree superuser account details
# Demo dataset includes its own users — see docs/demo.md
#INVENTREE_ADMIN_USER=admin
#INVENTREE_ADMIN_PASSWORD=admin
#INVENTREE_ADMIN_EMAIL=admin@localhost

# Database configuration options
# DO NOT CHANGE THESE SETTINGS (unless you really know what you are doing)
INVENTREE_DB_ENGINE=postgresql
INVENTREE_DB_NAME=inventree
INVENTREE_DB_HOST=inventree-db
INVENTREE_DB_PORT=5432

# Database credentials - These should be changed from the default values!
# Note: These are *NOT* the InvenTree server login credentials,
#       they are the credentials for the PostgreSQL database
INVENTREE_DB_USER=pguser
INVENTREE_DB_PASSWORD=pgpassword

# Redis cache setup
# Refer to the documentation for other cache options
INVENTREE_CACHE_ENABLED=True
INVENTREE_CACHE_HOST=inventree-cache
INVENTREE_CACHE_PORT=6379

# Options for gunicorn server
INVENTREE_GUNICORN_TIMEOUT=90
```

</details>

<details>
<summary><code>compose.override.example.yaml</code></summary>

```yaml
services:
  inventree-proxy:
    ports: !reset []
    networks:
      - proxy
      - default

networks:
  default:
  proxy:
    external: true
```

</details>

<details>
<summary><code>Caddyfile</code></summary>

```caddyfile
# Example Caddyfile for InvenTree
# The following environment variables may be used:
# - INVENTREE_SITE_URL: The upstream URL of the InvenTree site (default: inventree.localhost)
# - INVENTREE_SERVER: The internal URL of the InvenTree container (default: http://inventree-server:8000)
# - INVENTREE_WEB_PORT: The port on which the InvenTree web server listens (default: 8000)
#
# Note that while this file is a good starting point, it may need to be modified to suit your specific requirements
#
# Ref to the Caddyfile documentation: https://caddyserver.com/docs/caddyfile


# Logging configuration for Caddy
(log_common) {
	log {
		output file /var/log/caddy/{args[0]}.access.log
	}
}

# CORS headers control (used for static and media files)
(cors-headers) {
	header Allow GET,HEAD,OPTIONS
	header Access-Control-Allow-Origin *
	header Access-Control-Allow-Methods GET,HEAD,OPTIONS
	header Access-Control-Allow-Headers Authorization,Content-Type,User-Agent,traceparent

	@cors_preflight{args[0]} method OPTIONS

	handle @cors_preflight{args[0]} {
		respond "" 204
	}
}

# Internal-only health check endpoint, on port 9090
# This only serves to check that the Caddy container is running correctly
:9090 {
	handle /api/system/health/* {
		reverse_proxy {$INVENTREE_SERVER:"http://inventree-server:8000"}
	}

	handle {
		respond 404
	}
}

# The default server address is configured in the .env file
# If not specified, the proxy listens for all http/https traffic
# If you need to listen on multiple addresses, or use a different port, you can modify this section directly
{$INVENTREE_SITE_URL:"http://, https://"} {
	import log_common inventree

	encode gzip

	request_body {
		max_size 100MB
	}

	# Handle static request files
	handle_path /static/* {
		import cors-headers static

		root * /var/www/static
		file_server
	}

	# Handle media request files
	handle_path /media/* {
		import cors-headers media

		root * /var/www/media
		file_server

		# Force download of media files (for security)
		# Comment out this line if you do not want to force download
		header Content-Disposition attachment

		# Authentication is handled by the forward_auth directive
		# This is required to ensure that media files are only accessible to authenticated users
		forward_auth {$INVENTREE_SERVER:"http://inventree-server:8000"} {
			uri /auth/
		}
	}

	# All other requests are proxied to the InvenTree server
	reverse_proxy {$INVENTREE_SERVER:"http://inventree-server:8000"} {

		# If you are running behind another proxy, you may need to specify 'trusted_proxies'
		# Ref: https://caddyserver.com/docs/json/apps/http/servers/trusted_proxies/
		# trusted_proxies ...
	}
}
```

</details>

## Documentación

- [Guía oficial de instalación con Docker](https://docs.inventree.org/en/stable/start/docker_install/)
- [Introducción a Docker para InvenTree](https://docs.inventree.org/en/stable/start/docker/)
- [Configuración de InvenTree](https://docs.inventree.org/en/stable/start/config/)
- [Copias de seguridad de InvenTree](https://docs.inventree.org/en/stable/start/backup/)
