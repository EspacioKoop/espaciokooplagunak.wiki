# Guía de instalación

Dos vías; para una mesa de juego normal, la recomendada es Docker. Solo el
**anfitrión** (normalmente el GM) instala algo — la tripulación se conecta con
el cliente del juego al puerto del anfitrión.

## Vía recomendada: asistente

```bash
git clone https://github.com/VaroTv7/espaciokooplagunak.git
cd espaciokooplagunak
python3 tools/instalar.py
```

El asistente (sin dependencias fuera de la biblioteca estándar de Python):

- autodetecta sistema, distribución y gestor de paquetes;
- comprueba los requisitos de cada vía (Docker o nativa) y **muestra** el
  comando de instalación de dependencias — nunca instala paquetes por su cuenta;
- genera `docker/.env` con un `BRIDGE_TOKEN` seguro;
- ofrece un menú para puertos, escenario, token y sondeo;
- enlaza el módulo de Foundry en tu instalación local.

Detalle completo: [docs/INSTALACION.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/INSTALACION.md).

## Vía manual con Docker

```bash
cd docker
cp .env.example .env        # edita .env y define BRIDGE_TOKEN (openssl rand -hex 32)
docker compose up -d --build
```

Comprobación: `curl http://localhost:8090/healthz`. Los clientes de la
tripulación se conectan al puerto `35666` del anfitrión (LAN).

Detalle, variables y límites: [docker/README.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docker/README.md).

> **Imágenes preconstruidas (GHCR):** el workflow `docker-publish.yml` publica
> `espaciokooplagunak-server` y `espaciokooplagunak-bridge` en GHCR con cada
> tag `v*`. Aún no existe el primer tag, así que hoy la única vía es compilar
> con `--build`. Cuando haya versión publicada, `docker/README.md` documenta
> cómo consumirla sin compilar (override con `build: !reset null`).

## Compilación nativa (Linux)

Para desarrollo o para jugar sin Docker: requiere `cmake`, `ninja`,
`libsdl2-dev` y el motor SeriousProton como repositorio hermano. Pasos y
solución de problemas: [docs/BUILDING.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/BUILDING.md).

## Módulo de Foundry VTT

Verificado con Foundry **v11.302** (solo importa la versión del anfitrión; los
jugadores entran por navegador). Instalación manual, sin manifiesto todavía:

```bash
ln -s /ruta/a/espaciokooplagunak/foundry-module \
      /ruta/a/FoundryVTT/Data/modules/espaciokoop-lagunak
```

Activa «Espaciokoop Lagunak — Puente de mando» en el mundo y, en los ajustes
del módulo (solo el navegador del GM), configura la URL del puente
(`http://localhost:8090`) y el `BRIDGE_TOKEN` de `docker/.env`. Detalle:
[foundry-module/README.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/foundry-module/README.md).

## Seguridad — lo mínimo que hay que saber

- **Nunca publiques el puerto 8080 del juego**: su `/exec.lua` ejecuta Lua
  arbitrario. Solo el puente lo alcanza, dentro de la red interna de compose.
- El puente escucha **solo en loopback** por defecto (`BRIDGE_BIND=127.0.0.1`)
  y habla HTTP sin TLS: para usarlo desde otro equipo, túnel SSH, VPN o proxy
  HTTPS — nunca directamente a Internet.
- Modelo de amenazas completo: [SECURITY.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/SECURITY.md).
