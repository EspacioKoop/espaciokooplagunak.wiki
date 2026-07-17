# Roadmap y estado

El roadmap canónico (con cada casilla y su evidencia) vive en el
[README](https://github.com/VaroTv7/espaciokooplagunak/blob/main/README.md#roadmap).
Esta página es el resumen orientativo. Actualizada: 2026-07-17.

| Fase | Qué es | Estado |
|---|---|---|
| 0 — Base colaborativa | Historial, licencia, normas, CI del fork | ✅ Completada |
| 1 — Primera iteración jugable | Compilación propia, escenario propio, dos puestos conectados | ✅ Completada |
| 2 — Docker y API segura | Servidor headless reproducible + puente con contrato v0 | ✅ Completada y verificada; flecos cerrados (smoke en CI #74, imágenes GHCR #83) |
| 3 — Integración con Foundry VTT | Módulo GM, trayectos, eventos, gestión de nave | 🔶 **En curso** |
| 4 — Experiencia cooperativa | Campaña, editor completo, accesibilidad, política de versiones | ⬜ Pendiente |
| 5 — Distribución mantenible | Artefactos automatizados, notas de versión, cadencia con upstream | ⬜ Pendiente |

## Fase 3 en detalle

Hitos verticales ya cerrados:

- Estado de nave visible para el GM (sondeo autenticado).
- Llegada de «Primera guardia» deduplicada en el diario de Foundry.
- Destino y ETA en `/v1/state` y en la ventana de Foundry.
- Pausa/reanudación de extremo a extremo (la aceleración queda pendiente
  porque la API Lua del juego no la expone).
- **Mapa vivo Neo Geo** — ventana GM con campo de estrellas, paralaje y
  contactos ([PR #73](https://github.com/VaroTv7/espaciokooplagunak/pull/73), fusionado 2026-07-14).
- **Avería como palanca del GM** — `set_system_health` + coolant/repair_crew
  ([PR #81](https://github.com/VaroTv7/espaciokooplagunak/pull/81), fusionado 2026-07-14).
- **Acciones de tempo cubiertas por tests** ([PR #72](https://github.com/VaroTv7/espaciokooplagunak/pull/72), fusionado 2026-07-14).
- **Campañas y personajes enlazados en el editor** ([PR #71](https://github.com/VaroTv7/espaciokooplagunak/pull/71), fusionado 2026-07-14).
- **Puestos y permisos por jugador** — elección de puesto por jugador y
  corrección GM ([PR #163](https://github.com/VaroTv7/espaciokooplagunak/pull/163), fusionado con smoke humano registrado).

Pendiente de la fase (sin empezar): gestión de motores/combustible/recursos,
encuentros inyectados por el GM, y la sesión completa de *Spelljammer* como
criterio de salida.

## Verificaciones manuales pendientes

- Smoke GUI del módulo en un Foundry real con licencia (issue #29) — la
  licencia impide automatizarlo en CI.
- Playtest humano de la localización Español (España) (issue #28).

## Decisión abierta

El primer **tag `v*`** disparará la primera publicación real de imágenes en
GHCR (issue #82 dejó el mecanismo listo). Elegir versión y momento es una
decisión de proyecto pendiente.
