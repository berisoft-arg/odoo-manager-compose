# CHANGELOG — Odoo Manager Compose (OMC)

## [1.1.0] - 2026-09-22

- **AFIP WSAA (monitor)**: vencimiento por BD (alias/CUIT/tipo, notAfter/días, niveles ok/warn≤30/critical≤7/vencido, cache 20s) — §5.7/§14, `src/omc/monitor/app.py:366`. Incluye renew semanal certbot + `certbot delete`.
- **Desarrollo (IDE + navegador) — opción 13**: `.vscode/{settings,extensions,launch,tasks}.json` (generados desde `vscode-*.json.tpl`, merge no destructivo con `.bak`, soporte jsonc con `//`) + `opencode.json` (`$schema` `opencode.ai/config.json`, `instructions ["AGENTS.md"]`, `anomalyco.opencode` recomendado siempre, primero en `extensions.json`, Codium open-vsx), detección `codium>code>code-oss` (auto), `opencode` en terminal integrado (`Ctrl+Esc` split, `Ctrl+Shift+Esc` nueva) instala `anomalyco.opencode` auto, `omc dev|ide [--ide codium|vscode|auto] [--instalar|--solo-generar]`, `omc crear --ide`, menú 13 + submenú Dev (configurar/verificar/extensiones Chrome/regenerar AGENTS), `AGENTS.md` enriquecido con IDE/Navegador + **My Odoo Webkit** 1.3.0 `fdohfkgekkoehlofibieijojjcmlbdok` (Model inspector/Record viewer/Field explorer/ORM snippets/Shell) — §7.6, `src/omc/flows.py:2327`.
- **Proxy multinstancia (nginx compartido)**: nuevo proyecto central `proxy`
  (`omc proxy init`: compose + red externa `omc-proxy` + nginx único en 80/443),
  `omc web --proxy/--standalone`, sites por subdominio en `conf.d/` con TLS
  centralizado (certonly apex + www, reuso sin re-emitir, renew por cron),
  templates nginx parametrizados con `{{ODOO_HOST}}`; sites proxy sin
  `upstream`: `resolver 127.0.0.11` + `proxy_pass` con variable (un backend
  caído no voltea al resto). Opción 11 del menú.
- **Migrar a otro VPS**: `12) Migrar instancia a otro VPS` (paquete completo) —
  `stop odoo` (o `--consistente` con `stop db`), backup por BD, empaqueta
  `bundle+full_backup+env` en `migrar_<host>_<ts>.tar.gz` con `MANIFEST.json` (proxy excluido, solo prod).
- **Seguridad en restore**: `odoo neutralize -d` opt-in solo-dev
  (`--neutralizar`, pregunta default NO).
- **Agentes**: `AGENTS.md` por proyecto, `omc list/doctor --json` (doctor exit 2
  con errores), `omc logs/update/test`, resumen de omitidos y drift en `sync`,
  aviso de conflictos de versiones en requirements.
- **Reproducibilidad**: SHA fijado en `repos.json` (+ export en bundle),
  aviso de drift con `omc addons pull` para actualizar.
- **Mailpit en dev**: buzón local (`:8025`, SMTP interno 1025), `list_db = False`,
  `.env.example` sin secretos.

## [1.1.1] - 2026-09-22

- **Fix**: menú captura `assets/images/menu.png` 598x433 con 13) Desarrollo (banner 1.1.0), comentario `src/omc/flows.py:2567` 1..13 + 0 Salir (14 items), licencia SPDX string `AGPL-3.0-only`.
- **Docs**: `Manual §1.1` `.env` ignorado + `.env.ejemplo` sin `VPS_*` + `list_db=False` oculta `/web/database/manager`, `§5.7` `production` vs `ENTORNO=produccion`, `§7.3` snippet `resolver 127.0.0.11 valid=10s` dinámico vs clásico `upstream`.

## [1.1.2] - 2026-09-22

- **Dev prod-gating**: `opencode` siempre en dev (por proyecto, `.vscode` + `opencode.json` con `anomalyco.opencode`), nunca en prod VPS; en prod solo con `--force` genera `opencode.json` en modo terminal sin `.vscode`/IDE/extensión (advertencia).

## [1.1.3] - 2026-09-23

- **Docs: global + Dónde vive**: instalación global para root + cualquier usuario con `pipx` (`PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin --global`) y con `pip` (`sudo pip install --break` → `/usr/local/bin`), `§15.1` + verificación desde `/`, `/opt`, `/home`; `§13 Dónde vive` simplificado a proyectos en `/opt/<nombre>` por convención Odoo (`/opt/odoo`).

## [1.1.4] - 2026-09-23

- **Fix: `list_db = True` siempre** (dev y prod, manager por IP:puerto sin nginx; https sigue con `return 404`): `odoo.conf.tpl:12` + tests + `Manual §1.1/§3` (tras crear la BD pasar a `False` + restart).
- **Marca OMC**: `Generado por omc` → `OMC` en templates (`odoo.conf`, `docker-compose.*`, `env.ejemplo`, `agents-proyecto`, `vscode-settings`, `Dockerfile`, `compose-migrate`) + `flows.py` stub + `migrate.py`.

## [1.1.5] - 2026-09-24

- **Menú agrupado + proxy guiado**: menú por fases (Crear / Publicar / Operar) sin renumerar + pie con flujo habitual; `web --proxy` sin proxy inicializado ofrece `proxy init` en menú (antes abortaba al menú); pausa `Enter para volver` tras errores; staging/modo explícitos (`ENTER=no=real`). Tests + `Manual §3/§7.3/§12`.
- **Menú título plano + deps con checklist**: título sin fondo azul ni foco inicial (solo la opción con foco al navegar); `run_deps` y `elegir_repo_guiado` usan el mismo `checklist` paginado de repos/módulos (con fallback textual). Tests.

## [1.1.6] - 2026-09-24

- **Deploy espera ESC**: tras el `pulling`/`build` muestra resumen (`ps` + URL/logs o hints de puertos/`429`) y espera `ESC` para volver al menú (`Enter` no vuelve); sin tty no espera. `Manual §4.5`.

## [1.1.7] - 2026-09-24

- **Selector solo entornos**: `¿En qué proyecto?` nunca ofrece `proxy [infraestructura]` (filtro por `ENTORNO` en `elegir_proyecto`; explícito `--proyecto` a infra se rechaza; `migrar-vps --todo` filtra por `ENTORNO`); `logs` sigue permisivo. `Manual §4.6`.
- **Checklist título plano + monitor ESC**: título sin fondo en checklist (igual que menú central); menú 6 espera `ESC` para copiar el token (vista del servicio y token nuevo). `Manual §14`.

## [1.1.8] - 2026-09-24

- **Cosmética Bootstrap + menú 01-11**: monitor con paleta docs Bootstrap (header morado `#712CF9`, claro/blanco y oscuro `#212529`) y dropdown Claro/Oscuro/Auto con iconos SVG; menú principal `01 - 11`/`00` sin negrita ni paréntesis. `Manual §14`.

## [1.1.9] - 2026-09-24

- **Menú 9 restore ve sueltos**: listado `full_backup_*.tar.gz` + `*.dump` + carpetas con `db.dump` (antes: `(ninguno local)`); `*.dump` suelto va directo + `filestore*.tgz` hermano; flags `omc restore --db/--archivo/--drive/--local`. `Manual §9.2`.

## [1.2.0] - 2026-09-25

- **Restore valida filestore**: `validar_filestore()` inspecciona el tgz antes de borrar (prefijo `filestore/` OK, sin prefijo se auto-ubica con aviso, ilegible/vacío aborta sin tocar nada) + cuenta archivos al final. `Manual §9.2`.
- **Backup rclone opcional visible**: ante fallo de subida muestra resumen local + `✓` y mantiene `exit 1`; `--sin-rclone` (alias `--local`) saltea Drive; `omc backup --db/--sin-rclone/--local` + resumen + `ESC`. `Manual §9.2`.

## [1.2.1] - 2026-09-25

- **Gevent en prod como el HTTP**: `crear` pregunta `Puerto longpolling/gevent` también en producción (validado, `--gevent-port`); prod standalone publica `PUERTO:8069 + GEVENT:8072`, con nginx/proxy solo `expose`. `Manual §1.2/§4.2/§10/§12`.

## [1.2.2] - 2026-09-25

- **Menú 6 instala servicio persistente**: genera el unit systemd de usuario del monitor y lo habilita (`daemon-reload` + `enable --now`, conserva el token); pide `linger` con sudo una sola vez para sobrevivir reboot. `Manual §14`.

## [1.2.3] - 2026-09-25

- **Certbot solo a demanda**: `profiles: ["certbot"]` en ambos templates + fuera `command: sleep infinity` (nacía muerto con `unrecognized arguments: sleep infinity`); `run --rm certonly/renew` intacto. `Manual §7.2`.

## [1.2.4] - 2026-09-25

- **HTTPS ofrece programar renew**: al activar cert real, pregunta e instala el renew semanal en tu cron (ruta absoluta + `docker` absoluto + `--quiet`, sin duplicar, sin sudo); sin tty/binario solo informa la línea. `Manual §7.3/§9.1`.

## [1.3.0] - 2026-09-26

- **Odoo 20 para desplegar**: nuevo `versions/20.env` (`odoo:20` oficial + `postgres:16`); `crear --version 20`, `localizar`, `sync`, `addons`, `dev` y monitor lo aceptan (default sigue `18`). Migración de BD hacia 20 depende de `OCA/OpenUpgrade@20.0`: el mecanismo es genérico y avisa/aborta limpio si falta. `Manual §4.1/§16`.

## [1.3.1] - 2026-09-29

- **Fix monitor AFIP (nunca mostraba nada)**: el bloque leía la clave `pg` en vez de `postgres` (loop muerto) y pasaba dicts a `psql -d`; ahora itera `b["bd"]` saltando `postgres`. Tests incondicionales anti-enmascarado.

## [1.3.2] - 2026-09-29

- **Docs: actualizar repos descargados**: nueva `Manual §5.8` (`omc addons pull`, privados con token/SSH, `SHA` en `repos.json`, qué hacer después del `pull`: `sync` con `no`, `restart` y `update` por módulo).
- **Restore `--update-web`**: tras restaurar, `-u web` opt-in (regenera adjuntos de reportes/estilos) + hint si salen rotos; checklist post-restore en `Manual §9.2` (verificar fuente primero con `ir_attachment`).

## [1.4.0] - 2026-10-10

- **Blindaje anti-incidentes (post-mortem Sep-Oct 2026)**: veto a `omc addons quitar` (OMC suma, no quita; con test de rechazo); snapshot pre-mutate en `backups/.omc-snap/` con restore en una línea (sync, deps --fix, add, pull, bundle, update); regen de `addons_path` merge-only (preserva paths extraños + aviso + diff); bundle sin skips silenciosos (pendientes en `addons/.bundle-pendientes.json` + `--retry` + verificación post); stale bloqueante antes del rebuild; guard de árbol sucio antes de `sparse-checkout`; chequeo BD-vs-disco post-sync; `load_repos` aborta ante json corrupto; historial append-only de operaciones (comando + respuestas + snapshots); receta documentada de recuperación (Update Apps List + install/upgrade, los `uninstallable` no se revierten solos). `Manual §6`, README, tests por guard.
- **Convención en inglés**: carpeta ejemplo `~/omc-projects` en mensaje visible + docs.
- **Docs: instalar OMC en WSL2**: nuevo `Manual §15.2` (docker-ce oficial, clone en `~` con `autocrlf false`, convención `/opt` como en VPS con sudo único, recursos solo mencionados, `ODOO_ADMIN_PASSWORD` preventivo, verificación con `which`, proyecto `prueba` + limpieza con `down -v`, y gotchas); resumen en `README ## Instalación` + perfiles de entorno en `AGENTS.md`; se elimina `Guia-WSL.md` plegada al Manual.

## [1.5.0] - 2026-10-10

- **Fix crítico: pull filtrado truncaba `repos.json`**: `omc addons pull <repo>` guardaba solo la entrada filtrada, borrando las demás (causa raíz del incidente Sep-Oct 2026: siguiente regen escribía `addons_path` con un solo repo → 500 masivo). Ahora guarda siempre la lista completa + test de regresión.
- **Pull con menú de aplicación**: tras el pull analiza el diff (`git diff SHA viejo..nuevo`) y clasifica por archivo (modelos/vistas/datos/assets→`-u`, solo-Python→restart, requirements→sync, docs/tests→nada); sin cambios no sugiere nada; menú de una confirmación (aplicar sugerido por default, restart, update multi en un comando + restart, rebuild, sync completo, nada); en prod ofrece backup antes del `-u`; sin tty solo informa. Vive en el menú 2 (tras descargar, antes de deps, default no) y en `omc addons pull [--db BD]` directo. Cada mutación git deja su línea (`repo: viejo..nuevo (N commits)`).
- **Docs: aplicar cambios post-pull**: `Manual §5.8` ahora explica que el `-u` va con `omc update` (contenedor efímero; con `exec` sale `Address already in use`), cuándo basta `restart`, la receta dev-primero (`backup → restore --neutralizar → omc test → omc update prod`) y que `addons pull <repo>` filtra por el campo `repo` de `repos.json` (no la URL).

## [1.5.1] - 2026-10-11

- **Fix menú 2: responder No a módulos nuevos salteaba el pull**: el `return` temprano devolvía al menú antes del gate `¿Hacer git pull...?` (pro-menú: ahora la rama No igual ofrece el pull y solo vuelve si tampoco hay pull; helper `_gate_pull` compartido, sin doble pregunta).
- **Pull honesto con sparse**: el diff se parte en materializado (clasifica y sugiere) vs módulos nuevos fuera del sparse (se listan con destino `menú 2 » Descargar módulos nuevos`, excluidos del `-u`; ese flujo ya hace `sparse-checkout add` + validación). Sin preguntas nuevas, sin auto-materializar, sin auto-instalar.

## [1.5.2] - 2026-10-24

- **Fix rclone config: `device or resource busy`**: el conf estaba montado `:ro` en el compose pero `rclone config` necesita escribir el token. Ahora prefiere rclone del host (`rclone config --config`); sin host, usa el contenedor con el conf montado `:rw`.

## [1.5.3] - 2026-10-24

- **Fix rclone config: migrar `:ro` → `:rw` en compose existente**: proyectos creados antes del fix tenían el conf montado `:ro`; ahora `modo_configurar_rclone` lo migra automáticamente antes de correr `rclone config` en el contenedor (idempotente, no toca nada si ya es `:rw`).

## [1.5.4] - 2026-10-24

- **Fix rclone config: mount de directorio en vez de archivo individual**: el conf montado como archivo único no se puede renombrar (`device or resource busy`) aunque sea `:rw` — rclone config lo renombra para hacer backup antes de escribir. Ahora se monta `./scripts:/config/rclone` (directorio), migrando automáticamente los mounts `:ro` y `:rw` de proyectos previos. Nuevo proyecto + migración idempotente.

## [1.5.6] - 2026-12-20

- **Fix `migrar-vps` con subida fallida**: si `backup.sh` termina con error (ej. rclone desautorizado) pero el `full_backup` local sí se generó, `migrar-vps` ya no descarta el backup: empaqueta el tar local más reciente (por mtime) con warning. Solo omite si no existe ningún backup local.
- **Docs backups**: guía paso a paso para Backblaze B2 (recomendado, sin OAuth, clave estática) en `Manual §7.5`; alternativa Google Drive con nota de caducidad del refresh token en modo *Testing*. README actualizado.

## [1.5.5] - 2026-11-09

- **`migrar-vps` sube el paquete a Drive**: tras generar `migrar_<host>_<ts>.tar.gz`, si el proyecto tiene rclone listo (servicio en compose + conf con sección), con tty pregunta `¿Subir el paquete a Drive?` (default sí) y lo sube a `<remote>:<proyecto>/` junto a los backups (copia temporal en `backups/`, limpiada al terminar); sin tty solo informa la ruta. Sin rclone no pregunta.

## [1.0.0]

Primera versión documentada: asistente + menú en loop, creación/operación de
instancias Odoo 17/18/19 con docker-compose, monitor web solo-lectura,
migración OCA, proyectos en `/opt` por default (`OMC_PROJECTS`/`OMC_HOME`).

### Ya resueltos (salieron de Solución de problemas)

- Healthcheck Postgres: `pg_isready` con `-d postgres` en plantillas.
- Monitor Odoo 18: detecta columna `cron_name` (antes pedía `name`).
- Imagen Odoo = Debian 12 (PEP 668): Dockerfile con `--break-system-packages`.
- Deps con URL `git+https`: Dockerfile instala git por apt.
- `odoo.conf` montado sin `:ro` en plantillas (evita `couldn't write the config file`).
- Odoo 19: sin línea `logfile` (= stdout).
