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

- Servidor headless reproducible + puente seguro vía `docker compose`, o
  compilación nativa en Linux.
- Asistente de instalación: `python3 tools/instalar.py`.
- Módulo de Foundry (v11.302 verificado) para el GM: estado de nave en vivo,
  destino/ETA, pausa/reanudación, y llegada del trayecto anotada una sola vez
  en el diario de Foundry.
- Escenario propio: «Lagunak: Primera guardia» (`scenario_90`), con modo de
  prueba individual.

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
