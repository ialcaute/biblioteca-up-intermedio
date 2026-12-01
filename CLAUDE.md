# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Gestor de libros y préstamos en Node.js (ESM, sin dependencias) sobre SQLite vía el módulo integrado `node:sqlite`. Requiere Node >= 22.13. Es el proyecto del taller Claude Code + Git de UP Phygital Lab: el foco está en diseñar y cambiar el esquema con migraciones versionadas en Git. README y comentarios están en español.

## Comandos

```bash
npm run migrar                          # crea datos/biblioteca.db y aplica migraciones pendientes
npm start                               # lista el catálogo (cli.js listar)
npm run cli -- <comando>                # CLI completa
npm test                                # unit + integración (SQLite en memoria; no tocan datos/)
node --disable-warning=ExperimentalWarning --test test/unit/multas.test.js   # un solo archivo de prueba
npm run sql -- "SELECT * FROM libros"   # consulta de SOLO LECTURA (--escribir como primer argumento para modificar)
npm run db:reiniciar                    # BORRA la base de desarrollo y la recrea
```

No hay linter ni build. CI (`.github/workflows/ci.yml`) corre las pruebas en Node 22 y 24. La base de desarrollo se puede cambiar con la variable de entorno `BIBLIOTECA_DB`; `datos/biblioteca.db` no se versiona.

## Arquitectura

Tres capas en `src/`:
- `cli.js` → interfaz de línea de comandos.
- `biblioteca.js` → lógica de negocio (clase `Biblioteca`, que recibe un repositorio por constructor; también las reglas de multa: 7 días de préstamo, $5 MXN por día de atraso).
- `datos/` → acceso a datos: `conexion.js` (abre SQLite, activa `PRAGMA foreign_keys = ON`, acepta `':memory:'`), `repositorio.js` (todo el SQL de consultas), `migraciones.js` (lee y valida archivos) y `migrador.js` (los aplica).

Las pruebas de integración crean una base `:memory:` por prueba (ver `test/integracion/ayuda.js`) y le aplican las migraciones reales, así que cualquier cambio de esquema se ejerce en ellas.

## Migraciones (la parte con más reglas)

El esquema vive solo en `migraciones/NNN_descripcion_en_minusculas.sql` (patrón `^\d{3}_[a-z0-9_]+\.sql$`, numeración continua y sin repetidos; lo verifica `test/unit/migraciones.test.js`). El migrador registra número, nombre y checksum SHA-256 (con saltos de línea normalizados) en la tabla `schema_migraciones`.

- Una migración ya en `main` **no se edita**: se corrige con otra nueva. Si cambia el checksum o el nombre de una ya aplicada, el migrador falla.
- Cada migración corre en una transacción que el migrador abre: **no escribas `BEGIN`/`COMMIT`** en el `.sql`. Si algo falla, se revierte completa.
- Tras cada migración se ejecuta `PRAGMA foreign_key_check`; si deja filas huérfanas, falla.
- Si la migración cambia datos existentes, debe migrarlos, no solo crear columnas vacías.
- `docs/modelo.md` (diagrama Mermaid) se actualiza **en la misma rama** que la migración.

Tablas actuales: `libros` (`isbn` PK, `titulo`, `autor`, `prestado`), `prestamos` (`id`, `isbn` FK, `usuario`, `fecha` ISO 8601, `devuelto`) y `schema_migraciones`.

## Cómo trabajar

Base de datos:
- Nunca edites una migración que ya exista en `origin/main`; crea una nueva con el siguiente número.
- Usa consultas parametrizadas (`?`), nunca concatenes valores en SQL.
- Nunca ejecutes `DROP TABLE` ni `DELETE` sin `WHERE` contra la base de desarrollo, ni borres `datos/biblioteca.db`.
- `npm run db:reiniciar` borra la base de desarrollo: solo lo corre la persona, nunca Claude.
- Cuando cambies el esquema, actualiza `docs/modelo.md` y muestra el `EXPLAIN QUERY PLAN` si el cambio afecta consultas.

Flujo:
- Cambios de esquema y tareas de más de un archivo: primero modo plan.
- Prueba primero: escribe la prueba, muestra que falla y después implementa hasta que pase.
- Nunca modifiques un test existente solo para que pase.
- No hagas `commit`, `push`, `merge`, `rebase` ni `reset` sin que la persona lo pida.
- Commits en español con Conventional Commits; las migraciones usan `feat(db):` o `fix(db):`.

Estilo:
- El acceso a datos es síncrono (`node:sqlite`).
- Nombres en español, camelCase en JS, snake_case en SQL.
- Comillas simples, punto y coma, 2 espacios.
- Mensajes de error con el dato que falló.

## Referencias del taller

El repo trae etiquetas `ref-m1`, `ref-m3`, `ref-m4`, `ref-m5` con la versión de referencia de la configuración de Claude Code de cada módulo (`git show ref-m1:CLAUDE.md`, `git diff ref-m4 -- .claude/settings.json`).
