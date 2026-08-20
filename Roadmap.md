# Roadmap y estado

El roadmap canónico (con cada casilla y su evidencia) vive en el
[README](https://github.com/VaroTv7/espaciokooplagunak/blob/main/README.md#roadmap).
Esta página es el resumen orientativo. Actualizada: **2026-08-20**.

> **Por qué esta página ya no enumera PRs.** Los enumeró hasta el #83 y se quedó
> parada un mes mientras el repositorio llegaba al #637. Una lista de hitos
> fusionados envejece más rápido de lo que nadie la mantiene, así que aquí van
> los frentes abiertos, que cambian mucho más despacio.

| Fase | Qué es | Estado |
|---|---|---|
| 0 — Base colaborativa | Historial, licencia, normas, CI del fork | ✅ Completada |
| 1 — Primera iteración jugable | Compilación propia, escenario propio, dos puestos conectados | ✅ Completada |
| 2 — Docker y API segura | Servidor headless reproducible + puente con contrato v0 | ✅ Completada y verificada; flecos cerrados (smoke en CI #74, imágenes GHCR #83) |
| 3 — Integración con Foundry VTT | Puestos para toda la tripulación, espacios andables, kit de escenas y editor | 🔶 **En curso** |
| 4 — Experiencia cooperativa | Campaña, editor completo, accesibilidad, política de versiones | ⬜ Pendiente |
| 5 — Distribución mantenible | Artefactos automatizados, notas de versión, cadencia con upstream | ⬜ Pendiente |

## Fase 3: en qué frentes se trabaja

- **Puestos de la tripulación.** Los ocho puestos de la matriz de autoridad
  emiten sus órdenes por la lista blanca versionada del puente, nunca por la API
  heredada. Con asistencia entre puestos y minijuegos deterministas por semilla.
- **Espacios por los que se anda dentro de la nave**, en 3D retro de consola de
  los 90: camarotes, luminarias y un minimapa con la tripulación.
- **Kit de escenas y catálogo de assets con procedencia.** Una playa y una sala
  de museo como bancos de pruebas. Regla dura: nada de arte ajeno sin ficha, y la
  cartela no puede mentir sobre lo que hay delante.
- **Editor de campañas, mapas, personajes y naves**, en su primera fase.

### Deuda conocida, dicha aquí y no escondida

- La playa y el museo **los abre solo el GM**: no cuelgan de ninguna puerta de la
  nave, así que la tripulación no los pisa.
- El museo tiene **18 estatuas 3D en el repositorio y enseña 3**. Lo que falta no
  es licencia —todas CC0 con ficha— sino la cartela de cada pieza.
- La **aceleración de tempo** sigue sin exponerse: la API Lua del juego no la da.

## Verificaciones manuales pendientes

- Smoke GUI del módulo en un Foundry real con licencia (issue #29) — la
  licencia impide automatizarlo en CI.
- Playtest humano de la localización Español (España) (issue #28).

## Decisión abierta

El primer **tag `v*`** disparará la primera publicación real de imágenes en
GHCR (issue #82 dejó el mecanismo listo). Elegir versión y momento es una
decisión de proyecto pendiente.
