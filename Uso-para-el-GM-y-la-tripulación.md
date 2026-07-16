# Uso para el GM y la tripulación

## La mesa

- **La tripulación** juega en Espaciokoop Lagunak: cada persona abre el cliente
  del juego, se conecta al anfitrión (puerto `35666`) y ocupa un puesto —
  timón, armas, ingeniería, ciencia, comunicaciones…
- **El GM** dirige desde Foundry VTT con el módulo del proyecto: ve el estado
  de la nave en vivo y ejerce sus palancas sin tocar la simulación por dentro.

## El escenario del fork: «Lagunak: Primera guardia»

`scenario_90_lagunak_primera_guardia.lua`: un trayecto con destino (Argia),
distancia y ETA reales publicados al GM. Al llegar, el módulo de Foundry anota
la llegada **una sola vez** en el Journal (evento deduplicado por id — la
sesión puede interrumpirse y reanudarse sin duplicar entradas).

Para probar en solitario (QA o aprender los controles) existe el **modo de
prueba individual**: `tools/run-solo-qa.sh` y
[docs/PRUEBA-INDIVIDUAL.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/PRUEBA-INDIVIDUAL.md).

## Qué ve y qué puede hacer el GM desde Foundry

| Capacidad | Estado |
|---|---|
| Estado de nave en vivo (posición, rumbo, velocidad, casco, energía, escudos, sistemas) | Disponible (polling autenticado) |
| Destino, distancia restante y ETA del trayecto | Disponible |
| Pausar / reanudar la simulación | Disponible (aceleración pendiente: la API Lua del juego no la expone) |
| Llegada anotada en Journal, deduplicada | Disponible |
| Anotar el estado actual en un diario | Disponible |
| Mapa vivo (starfield con contactos cercanos, estética Neo Geo) | En revisión (PR #73) |
| Provocar averías / reparaciones como palanca narrativa (`set_system_health`) | En revisión (PR #81) |
| Editor de contenido integrado (mapas, naves, campañas) | Base disponible; enlazado de campañas en revisión (PR #71) |

El puente solo acepta **órdenes de una lista blanca cerrada** (impulso, warp,
rumbo, escudos, potencia de sistemas, pausa) — nunca código libre. Contrato
completo: [bridge/README.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/bridge/README.md).

## Filosofía de autoridad

Foundry es autoritativo para la **narrativa** (personajes, diarios, escenas);
Espaciokoop Lagunak lo es para la **verdad de la nave** (posición, sistemas,
daños). La reparación normal sigue siendo trabajo de la tripulación en su
estación; las palancas del GM son causas narrativas, no un mando a distancia.
Diseño completo: [docs/FOUNDRY.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/FOUNDRY.md).

## Idioma

El proyecto se desarrolla en español (España); la localización tiene guía de
estilo propia y pruebas automáticas. Pendiente: playtest humano de la
traducción (issue #28).
