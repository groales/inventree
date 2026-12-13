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
   cp Caddyfile.example Caddyfile
   ```

   En PowerShell puedes usar `Copy-Item .env.example .env` y `Copy-Item Caddyfile.example Caddyfile`.

2. Edita `.env` antes de iniciar el despliegue:
   - Cambia `INVENTREE_DB_USER` y `INVENTREE_DB_PASSWORD` por credenciales propias y robustas. Son credenciales de PostgreSQL, no las del usuario de InvenTree.
   - Configura `INVENTREE_SITE_URL` con la URL que utilizarán los usuarios. Para acceso local, el ejemplo usa `http://localhost`; para acceso desde la red, indica el nombre DNS o la dirección del servidor.
   - Revisa `INVENTREE_EXT_VOLUME`. Por defecto es `./inventree-data`, un directorio persistente junto al proyecto.
   - Ajusta `INVENTREE_HTTP_PORT` o `INVENTREE_HTTPS_PORT` solo si los puertos predeterminados están ocupados. Si cambias el puerto HTTP, incluye el puerto en `INVENTREE_SITE_URL`.

   No guardes credenciales reales en el repositorio. `.env` y `Caddyfile` están excluidos por `.gitignore`; conserva esa exclusión.

3. Comprueba que Compose puede interpretar la configuración:

   ```sh
   docker compose config
   ```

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
- `Caddyfile.example`: plantilla para generar el `Caddyfile` requerido por el servicio proxy.
- `compose.override.example.yaml`: ejemplo opcional para conectar el proxy a una red externa; cópialo como `compose.override.yaml` y adapta la red antes de usarlo.

## Documentación

- [Guía oficial de instalación con Docker](https://docs.inventree.org/en/stable/start/docker_install/)
- [Introducción a Docker para InvenTree](https://docs.inventree.org/en/stable/start/docker/)
- [Configuración de InvenTree](https://docs.inventree.org/en/stable/start/config/)
- [Copias de seguridad de InvenTree](https://docs.inventree.org/en/stable/start/backup/)
- [Actualización desde versiones anteriores a 1.0.0](https://docs.inventree.org/en/stable/start/migrate/#updating-from-pre-100)
