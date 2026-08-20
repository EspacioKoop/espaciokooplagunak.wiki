# Espaciokoop Lagunak

Fork comunitario de [EmptyEpsilon](https://github.com/daid/EmptyEpsilon) —
simulador cooperativo de puente de mando espacial — orientado a integrarse con
**Foundry VTT** para campañas de rol tipo *Spelljammer*: Foundry lleva la
narrativa; Espaciokoop Lagunak, la vida operativa de la nave; un puente seguro
conecta ambos.

**Estado: Fase 3 — integración prioritaria con Foundry VTT** (fases 0–2
completadas y verificadas). Detalle en [[Roadmap]].

## Por dónde empezar

| Si eres… | Empieza por |
|---|---|
| Director de juego / anfitrión | [[Guía de instalación]] y después [[Uso para el GM y la tripulación]] |
| Jugador de la tripulación | [[Uso para el GM y la tripulación]] (te conectas al puerto del anfitrión, sin instalar nada más) |
| Desarrollador o agente de IA | [[Guía de desarrollo]] |

## Qué funciona hoy

*Puesto al día el 2026-08-20. Este resumen se queda corto en cuanto se trabaja
un par de días: el estado que manda es el del
[README](https://github.com/VaroTv7/espaciokooplagunak/blob/main/README.md).*

- Servidor headless reproducible + puente seguro vía `docker compose`, o
  compilación nativa en Linux.
- Asistente de instalación: `python3 tools/instalar.py`.
- **Módulo de Foundry** (v0.4.0; Foundry v11, verificado en 11.302). Ya no es
  solo un panel de GM:
  - **Espacios operativos de puesto** para toda la tripulación, no solo para el
    GM. Los **ocho** puestos de la matriz de autoridad —capitán, navegación,
    ingeniería, sensores, comunicaciones, armas, enlace y control de daños—
    emiten sus órdenes por una lista blanca versionada del puente, nunca por la
    API heredada.
  - **Asistencia entre puestos** con minijuegos de destreza deterministas por
    semilla.
  - **Espacios por los que se anda dentro de la nave**, en 3D retro de consola de
    los 90: camarotes, luminarias, y un minimapa que muestra dónde está cada
    tripulante.
  - **Nivel de alerta compartido con toda la mesa**, incluido quien entra tarde.
  - Estado en vivo, destino y ETA, bitácora deduplicada y primera fase del editor
    de campañas.
- Escenario propio: «Lagunak: Primera guardia» (`scenario_90`), con modo de
  prueba individual.

### Lo que todavía NO hace, y conviene saberlo

- La **playa** y la **sala del museo** existen, pero **la tripulación no las
  visita**: no cuelgan de ninguna puerta de la nave, así que hoy las abre solo el
  GM desde la barra de escena.
- El museo tiene **18 estatuas 3D en el repositorio y enseña 3**. Lo que falta no
  es licencia —todas son CC0 con su ficha— sino la cartela de cada pieza.

## Documentación canónica (en el repositorio)

Este wiki es la capa de entrada; el detalle vive versionado junto al código:

- [README](https://github.com/VaroTv7/espaciokooplagunak/blob/main/README.md) — estado, roadmap y estructura.
- [docs/FOUNDRY.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/FOUNDRY.md) — diseño de la integración.
- [docs/INSTALACION.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/INSTALACION.md) — asistente de instalación.
- [SECURITY.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/SECURITY.md) — modelo de amenazas; léelo antes de exponer nada a la red.
- [AGENTS.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/AGENTS.md) y [CONTRIBUTING.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/CONTRIBUTING.md) — cómo se colabora aquí.

> Espaciokoop Lagunak **no** es el proyecto oficial EmptyEpsilon. Código,
> recursos y documentación anteriores al fork pertenecen a sus autores
> originales (GPL-2.0). Proyecto original: <https://github.com/daid/EmptyEpsilon>.
