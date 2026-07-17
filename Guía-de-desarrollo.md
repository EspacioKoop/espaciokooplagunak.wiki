# Guía de desarrollo

Lectura obligatoria antes de tocar nada:
[AGENTS.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/AGENTS.md)
(contrato operativo, aplica a personas y agentes de IA) y
[CONTRIBUTING.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/CONTRIBUTING.md).

## Mapa del repositorio

| Ruta | Qué es |
|---|---|
| `src/`, `scripts/`, `resources/`, `packs/` | Juego C++17 + escenarios Lua, heredados de EmptyEpsilon |
| `bridge/` | Puente FastAPI: contrato v0 cerrado sobre el servidor headless — la única pieza que habla con `/exec.lua` |
| `foundry-module/` | Módulo de Foundry VTT (GM), adaptativo v11/v12/v13 |
| `docker/` | Imagen del servidor + compose de `game` + `bridge` |
| `tools/` | Asistente de instalación, i18n, empaquetado del módulo, QA en solitario |
| `docs/` | Documentación propia del fork (build, Foundry, API heredada, upstream…) |

## Compilar

SeriousProton vive como repositorio **hermano** (no submódulo):

```bash
cmake -S . -B build -G Ninja -DSERIOUS_PROTON_DIR=../SeriousProton -DWARNING_IS_ERROR=1
cmake --build build --parallel
```

Detalle y dependencias: [docs/BUILDING.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/BUILDING.md).

## Las suites de pruebas (ejecuta la del área que toques)

```bash
# Lua: sintaxis de todos los escenarios (job LuaTest de CI)
find scripts -type f -iname '*.lua' -print0 | xargs -0 -n 1 luac -p

# C++ (CTest): codec y almacén del editor de contenido
cmake ... -DBUILD_CONTENT_RESOURCE_TESTS=ON
ninja -C build content_resource_tests content_library_store_tests && ctest --test-dir build -R content

# Python (pytest): el puente, con el juego mockeado
cd bridge && pip install -r requirements-dev.txt && pytest

# Node: lógica pura del módulo Foundry (sin Foundry real)
node --test foundry-module/tests/*.test.mjs
```

## CI (nueve workflows)

| Workflow | Cubre |
|---|---|
| `cicd.yml` | Builds Linux (con CTest) / macOS / Windows-cross + LuaTest |
| `docker.yml` | Ambas imágenes + pytest del puente |
| `foundry-module.yml` | Suite Node del módulo |
| `tools.yml` | Tests de `tools/` |
| `codeql.yml` | Análisis estático |
| `semgrep.yml` | Análisis estático (reglas Semgrep) |
| `trivy.yml` | Escaneo de vulnerabilidades de las imágenes Docker |
| `label.yml` | Etiquetado automático de PR según rutas modificadas |
| `docker-publish.yml` | Publica imágenes en GHCR con tag `v*` (actions fijadas por SHA) |

## Flujo de trabajo

- Ramas desde `main` (`feature/`, `fix/`, `docs/`, `test/`…); todo entra por
  **pull request** con review. Nada de `push --force` ni reescritura de historial.
- El issue es el contrato de alcance; el PR registra implementación y
  verificación real (comandos ejecutados y su resultado — no afirmes que algo
  funciona sin haberlo comprobado).
- Sincronización con upstream EmptyEpsilon: rama `upstream/AAAA-MM-DD` y merge
  sin mezclar con funcionalidades propias —
  [docs/UPSTREAM.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/UPSTREAM.md).

## Regla de seguridad no negociable

El endpoint heredado `/exec.lua` ejecuta Lua arbitrario recibido por red.
**Nunca** se expone a Foundry, a una LAN no confiable ni a Internet; todo el
Lua que llega al juego se define en `bridge/app.py`, y el cliente solo aporta
valores tipados y acotados. Si tu cambio toca esa frontera, léete antes
[SECURITY.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/SECURITY.md)
y [docs/API_HTTP.md](https://github.com/VaroTv7/espaciokooplagunak/blob/main/docs/API_HTTP.md).
