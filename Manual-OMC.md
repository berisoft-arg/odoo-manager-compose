# Odoo Manager Compose — Manual completo

> En este manual, **Odoo Manager Compose** y su abreviatura **OMC** se usan
> indistintamente (`omc` es el comando).
>
> `omc` (paquete `pip install odoo-manager-compose`) — Odoo Manager Compose: crea, opera y migra
> instancias Odoo con docker-compose. Versiones Odoo 17 / 18 / 19 / 20, entornos desarrollo / producción.
>
> **Uso diario: solo `omc`, sin argumentos.** Se abre el menú (opciones 1-13, `0` para salir)
> y todo se elige ahí: crear, descargar módulos, localizar, nginx, rclone, monitor, GitHub,
> backup, restore, migrar, proxy, migrar a otro VPS, desarrollo (IDE + navegador). Al terminar cada acción vuelve al menú
> (el deploy espera `ESC`, los errores piden `Enter` antes de volver).
> Los subcomandos directos (`omc crear --flags`, `omc addons ...`, etc.) existen como
> **atajos avanzados** (scripts, VPS sin tty); este manual los marca como tales.

## Índice

1. [Qué es y qué genera](#1-qué-es-y-qué-genera)
2. [Requisitos](#2-requisitos)
3. [Inicio rápido](#3-inicio-rápido)
4. [El asistente paso a paso](#4-el-asistente-paso-a-paso)
5. [Módulos: bundle, lista y terceros](#5-módulos-bundle-lista-y-terceros)
6. [`omc addons` (referencia avanzada)](#6-omc-addons-referencia-avanzada)
7. [Post-despliegue: sync y configuradores](#7-post-despliegue-sync-y-configuradores)
8. [Dependencias externas y Dockerfile](#8-dependencias-externas-y-dockerfile)
9. [Prod: nginx, HTTPS, backups y recursos](#9-prod-nginx-https-backups-y-recursos)
10. [Puertos y múltiples instancias](#10-puertos-y-múltiples-instancias)
11. [Docker útil](#11-docker-útil)
12. [Solución de problemas](#12-solución-de-problemas)
13. [Dónde vive](#13-dónde-vive)
14. [Monitor web](#14-monitor-web-src-omc-monitor-app-py-flask-solo-lectura)
15. [Instalación (venv, sin Docker)](#15-instalación-venv-sin-docker)
16. [Migración entre versiones Odoo](#16-migración-entre-versiones-odoo-oca)
17. [VPS (producción)](#17-vps-producción)

---

## 1. Qué es y qué genera

Asistente interactivo (con modo automático por flags) que genera proyectos Odoo listos para
`docker compose`, más un helper que descarga **solo los módulos elegidos** de grandes monorepos
con `git sparse-checkout` (clones de pocos MB con `git pull` futuro).

### 1.1 Estructura de un proyecto generado

```text
mi-proyecto/
  docker-compose.yml        # db (postgres) + odoo (+ nginx/certbot en prod con dominio)
  .env                      # versiones, passwords, puertos, tuning PG, límites, dominio (ignorado en git)
  .env.ejemplo              # plantilla sin secretos (sin VPS_*/secrets, copiar a .env y completar; commitear solo este)
  config/odoo.conf          # addons_path múltiple, workers, proxy_mode si hay nginx, list_db = True (manager por IP:puerto; tras crear la BD pasalo a False)
  nginx/nginx.conf          # solo prod con dominio
  letsencrypt/ certbot-www/ # solo prod con dominio
  scripts/
    backup.sh               # dump Postgres + filestore (+ rclone a Drive)
    restore.sh              # recrea BD + filestore
    rclone.conf             # tu config rclone (la creas con `omc rclone`)
    rclone.conf.ejemplo     # plantilla
  backups/                  # destino local de backups
  addons/
    custom/                 # TUS módulos propios (a mano, nada del helper clona acá)
    extras/                 # sueltos de Odoo Apps (unzip en subcarpeta propia)
    <dueño>/               # cualquier otro origen (carpeta del dueño de la URL)
    oca/<repo>/             # clones sparse OCA
    adhoc/<repo>/           # clones sparse AdHoc
    cybrosys/<repo>/        # clones sparse Cybrosys
    mates/<repo>/           # clones sparse Odoo Mates
    codize/<repo>/          # clones sparse Codize
    repos.json              # estado: repos/módulos/ramas/SHA (para pull y export)
  odoo-addons.py            # stub que delega en `omc addons` (sparse-checkout)
  AGENTS.md                 # guía para agentes (logs/update/test, reglas prod, + IDE/Navegador Dev 13)
  opencode.json             # config opencode ($schema opencode.ai/config.json, instructions ["AGENTS.md"], merge .bak) — opción 13 / --ide
  .vscode/settings.json, extensions.json (incl. anomalyco.opencode), launch.json, tasks.json  # IDE VS Code/VSCodium (opción 13)
  addons-bundle.json        # bundle con lo instalado (se genera solo; para clonar instancias)
  addons-bundle.ejemplo.json# plantilla para llenar
  requirements-odoo.txt      # deps Python detectadas (si hay)
  Dockerfile / .dockerignore# solo si hay dependencias Python
  README.md
```

Odoo ve cada repo por **`addons_path` múltiple** en `odoo.conf`, sin accesos directos:

```ini
addons_path = /mnt/extra-addons/custom,/mnt/extra-addons,/mnt/extra-addons/adhoc/odoo-argentina-ce
```

### 1.2 Dev vs prod

| Aspecto | desarrollo | producción |
|---|---|---|
| `restart` | `no` (no vuelve solo) | `always` |
| odoo | `--dev=all`, workers 0, 8072 expuesto | workers `min(2CPU+1, RAM/1GB)` (tope 16) + límites, `proxy_mode` si hay nginx; gevent remapeable igual que en dev |
| postgres | liviano (128MB shared_buffers, 50 conn) | tuneado (256MB, 100 conn, `command:`) |
| recursos | 1 CPU / 2G odoo | 2 CPU / 4G odoo (+ límites en db y nginx) |
| web | directa en `ODOO_PORT` | nginx + certbot opcional por dominio |
| backups | script local | script + rclone a Drive |
| mail | Mailpit dev (`:8025`, SMTP interno 1025, nada real sale) | real (configurar en Odoo) |

---

## 2. Requisitos

- Python 3.10+, Git y Docker con plugin compose (`docker compose version`).
- Para repos privados https: `export GITHUB_TOKEN=...` (por env nunca se guarda;
  el menú 7 puede guardarlo en `~/.config/omc/config.json` 0600, jamás en proyectos).
- Puertos libres en el host (el asistente los valida y sugiere libres).
- El menú usa banner ASCII, paneles y color sutil solo en terminal
  interactiva; con `NO_COLOR=1`, `TERM=dumb`, pipes o `--json` la salida es
  texto plano.

---

## 3. Inicio rápido

```bash
omc     # sin flags abre el menú
```

![Menú principal OMC — opciones 1-13 y 0 Salir (imagen referencial: las etiquetas se agrupan por fase)](assets/images/menu.png)

*Opción 1 pide: 1) Nombre  2) Entorno  3) Versión  4) Puertos (validados)  5) Passwords  6) ¿Desplegar? Al terminar vuelve al menú: los módulos NO se descargan acá. Flujo habitual: 1 (crear) → 2 (descargar módulos con bundle o lista, rama X.0 automática) → 3 (localización AR si la necesitas: deja m2crypto/SECLEVEL + ofrece aplicar con Dockerfile + rebuild). El menú agrupa por fase (Crear / Publicar [prod] / Operar) sin renumerar: 1-13 + 0 Sale.*

Abrir `http://localhost:PUERTO` y ver logs con `docker compose logs -f odoo`.

> Primera vez: `config/odoo.conf` viene con `list_db = True` para que puedas crear la BD
> por `http://IP:PUERTO/web/database/manager` (sin nginx). Tras crearla, pasalo a
> `list_db = False` y hacé `docker compose restart odoo` (seguridad prod).

Limpieza para reprobar (conserva imágenes):

```bash
cd /opt/mi-proyecto && docker compose down -v   # NO borra imágenes
docker ps            # vacío
rm -rf /opt/mi-proyecto
```

> Nunca `docker rmi` ni `docker system prune -a` si quieres conservar las imágenes.

---

## 4. El asistente paso a paso

### 4.1 Entorno y versión

El entorno cambia restart, debug y workers (ver tabla §1.2). La versión define Postgres
vía `versions/*.env`: **17 → postgres:15; 18/19/20 → postgres:16**.

### 4.2 Puertos (validados antes de generar)

Se valida puerto HTTP y gevent contra socket local + `docker ps`. Si está ocupado, avisa y
sugiere el primer libre. Avanzado sin menú: `--puerto`, `--gevent-port` (vale en dev y en prod).
En prod standalone se publican ambos (`PUERTO:8069` + `GEVENT:8072`); con nginx/proxy solo `expose`.
Si el deploy choca igual (carrera), el error indica quién ocupa el puerto.

### 4.3 Módulos (rama automática, nunca se pregunta)

Rama = versión (`18` → `18.0`). Una sola puerta `¿Qué instalar?`:

- **Plantilla bundle** (todo junto, ver §5).
- **Elegir de lista**: origen `OCA/Ad Hoc/Cybrosys/Odoo Mates/Otro` → repo por número/nombre/URL →
  módulos por número/nombre/`todo` (`1,5` o `auditlog,sentry`). Lo inexistente en esa rama se omite.
- **Nada**.
- **Modo directo avanzado** (sin menú, para scripts): flags `--addon oca/server-tools:auditlog`,
  `--bundle mi.json`, `--sin-addons`.

### 4.4 Dependencias y Dockerfile

Detecta `external_dependencies`, genera `requirements-odoo.txt` y ofrece `Dockerfile`
(pip con `--break-system-packages`, git por apt) pasando el compose a `build`.

### 4.5 Despliegue final

Pregunta `¿Desplegar ahora? (docker compose up -d --build)` con progreso **en vivo**
(el primer build tarda minutos: pull + pip). Al terminar muestra el resumen y espera
`ESC` para volver al menú (vos decidís cuándo volver; `Enter` no vuelve).
Avanzado sin menú: `--deploy` / `--sin-deploy`.

### 4.6 Solo instalador (proyecto existente)

El prompt `¿En qué proyecto?` solo lista entornos desplegados, nunca `proxy [infraestructura]`
(con `--proyecto` explícito a infra se rechaza con mensaje claro).

Avanzado sin menú (lo normal es la opción 2 del menú):

```bash
omc addons instalar --proyecto <ruta>   # bundle o lista, sin crear nada
```

---

## 5. Módulos: bundle, lista y terceros

### 5.1 Plantilla bundle (`addons-bundle.json`)

```json
{"modulos": [
  {"org": "oca", "repo": "server-tools", "modules": ["auditlog"]},
  {"org": "adhoc", "repo": "odoo-argentina-ce", "modules": ["l10n_ar_afipws"]},
  {"org": "mates", "repo": "odooapps", "modules": ["om_data_remove"]},
  {"org": "custom", "repo": "MiRepo", "url": "https://github.com/MiOrg/MiRepo",
   "branch": "18.0", "modules": ["mi_mod"]}
]}
```

Sin `branch` = rama automática. Hay `addons-bundle.ejemplo.json` de base en cada proyecto.
`"modules": ["*"]` baja el **repo entero** (a pedido explícito; los perfiles traen lista cerrada).

### 5.2 Terceros: Cybrosys y Mates (monorepos con ramas por versión)

Desde el menú opción 2 (Elegir de lista → origen cybrosys/mates). Avanzado sin menú:

```bash
omc addons add --repo CybroAddons --org cybrosys --odoo 18 <mod>
omc addons add --repo odooapps --org mates --odoo 19 om_data_remove
```

### 5.3 Pegar la URL directo (cualquier repo)

En la pregunta `Repo` (o en `add`/`list-modules`) puedes pegar la URL completa;
el programa infiere el origen, usa la rama de tu Odoo y lista los módulos numerados:

```text
Repo: https://github.com/ingadhoc/account-financial-tools
→ Listando adhoc/account-financial-tools rama 18.0 ...
```

Vale https y SSH. Si el repo no tiene la rama de tu Odoo, te muestra cuáles `X.0` sí
existen. Privados https requieren `GITHUB_TOKEN`.

> **Repo de un solo módulo** (ej `onlyone-odoo/dolares_arg`, con `models/`, `views/`,
> `__manifest__.py` en la raíz): el asistente lo detecta y lo clona entero en
> `addons/custom/<repo>` (ya cubierto por `addons_path`, sin elegir subcarpetas).

### 5.4 Otro repo y privados

Desde el menú opción 2 → Otro: pegás la URL y, si es un PR (rama de migración
ej `17.0-mig-web_dark_theme`), te lo pregunta y escribís la rama — lista e instala
desde ahí en vez de la `X.0` automática. El org queda como el dueño real
(ej `berisoft-arg`, que así sale en el bundle) y los clones existentes se actualizan
(`pull --ff-only`) antes de agregar, para que lo listado coincida con lo instalable.
Avanzado sin menú:

```bash
# Cargar tus enlaces al catálogo (quedan numerados en list-catalog y asistente):
omc addons catalog-add --org adhoc --repo account-financial-tools \
  --url https://github.com/ingadhoc/account-financial-tools --desc "Adhoc finanzas"
# O edita directo $OMC_HOME/addons-catalog.json (default /opt/omc; secciones oca/adhoc/cybrosys/mates/custom)
```

```bash
omc addons add --repo MiRepo --url https://github.com/MiOrg/MiRepo --branch 18.0 mi_mod
# SSH vale igual: --url git@github.com:MiOrg/MiRepo.git
export GITHUB_TOKEN=ghp_xxx   # privados https (por env: solo memoria, jamás en el proyecto)
```

### 5.5 GitHub: token + tu org/usuario (menú 7, o `omc github`)

Guarda token + org en `~/.config/omc/config.json` (0600, nunca en proyectos).
Da: **privados** (clone + API), **cuota** (5000 vs 60 req/h) y **búsqueda de dependencias
en tus repos** (`deps` revisa tu org primero). Token mínimo: classic PAT solo-lectura o
fine-grained Contents:read. Env `GITHUB_TOKEN`/`GITHUB_ORG` pisa lo guardado.

**Sin organización:** donde pide org poné tu **usuario** de GitHub (si el token valida,
se autocompleta solo). Tus repos van como `<usuario>/<repo>`. La contraseña no se usa
nunca (GitHub ya no acepta password para git: el token hace de password y OMC lo
inyecta por header sin guardarlo en el repo). El "name" y "company" del perfil son
fantasía: lo que vale es el **username** (dueño) + el **nombre corto** del repo
(`github.com/<username>/<repo>`).

### 5.6 Módulos propios

Directo en `addons/custom/` (tu git del proyecto los versiona, sin helper).

### 5.7 Localización AR AdHoc (menú 3, o `omc localizar --proyecto <ruta>`)

La opción 3 instala el bundle AdHoc en el proyecto elegido, guarda
`addons/localizacion.json` **con los requirements que trae el repo en esa rama**
(varían por versión de Odoo: se leen del clon descargado, no de una lista fija)
y ofrece correr `sync` (deps + Dockerfile con
m2crypto/SECLEVEL/cache + rebuild). Además genera `scripts/parametros_ar.sh`
(idempotente: crea `ir.config_parameter` si no existen, hoy `report.url`
→ `http://localhost:8069` y `afip.ws.env.type` → `homologation`) y ofrece fijarlos si ya hay BD creada.
Acordate de pasar `afip.ws.env.type` a `production` (inglés, Odoo/pyafipws) cuando factures de verdad — no confundir con `ENTORNO=produccion` (español, variable OMC del proyecto).
El monitor (opción 6, §14) muestra por BD el vencimiento del certificado WSAA
(alias/CUIT/tipo → `notAfter`/`días`, niveles `ok`/`warn ≤30`/`critical ≤7`/`vencido` con color e ícono).
En la creación ya no se pregunta localización:
ahí solo se crea el proyecto (los módulos van por opción 2/3 después).
Avanzado sin menú: `--localizacion argentina-adhoc` o `argentina-codize`. Tu flujo manual queda horneado en el Dockerfile:
`python3-m2crypto` por apt (M2Crypto fuera del pip), `SECLEVEL=2→1` y `cache`
de pyafipws con 777. No mezcles variantes AR en un proyecto
(mismo nombre de módulo en dos repos). En Odoo 20 el bundle AR aún no tiene
rama `20.0` upstream: se omite con aviso hasta que AdHoc/Codize la publiquen.

### 5.8 Actualizar repos ya descargados (pull)

```bash
cd /opt/mi-proyecto
omc addons pull                  # todos los clones (git pull --ff-only)
omc addons pull odoo-paintstore  # uno solo (nombre exacto del campo `repo` de addons/repos.json,
                                 # NO la URL; la rama se toma de la entrada)
omc addons pull --db <bd> odoo-paintstore  # deja la BD lista para el -u del menú
```

Hace `git pull --ff-only` en cada clon y anota el `SHA` nuevo en `addons/repos.json`
(verificable con `omc addons status` y con `git -C addons/... rev-parse HEAD`).
El pull filtrado **guarda la lista completa** (el filtro elige qué traer, nunca
qué guardar). Si tocaste código dentro del clon, **no** mezcla: avisa y lo deja
(commiteá/pusheá primero).

**Pull = novedades de lo tuyo; nuevos = menú 2.** El clon sparse es tu selección
de módulos: el pull clasifica y sugiere solo sobre lo materializado en disco
(proxy de instalados). Si el diff trae módulos nuevos fuera del sparse, el menú
los lista con destino `menú 2 » Descargar módulos nuevos` (ese flujo los agrega
al sparse, valida y avisa depends) y los excluye del `-u` sugerido.

**El pull analiza el diff y propone cómo aplicarlo** (también desde el menú 2,
que lo ofrece tras descargar y antes de deps). Clasificación por archivo:

| Cambio | Acción sugerida |
|---|---|
| `models/`, `controllers/`, `__manifest__`, `views/`, `data/`, `security/`, `i18n/`, `wizards/`, `report*/`, `static/`, `templates/`, `*.xml/csv/po/js/scss` | `-u` del módulo |
| otro `*.py` | `restart odoo` |
| `requirements*`, `Dockerfile*`, `setup.py`, `pyproject.toml` en raíz | `sync` completo |
| `tests/`, docs, `*.md`, `.github/` | nada |

Sin cambios dice "nada que aplicar" (ya no sugiere reiniciar de más). El menú
ofrece: aplicar sugerido (default, un Enter), restart, update, rebuild, sync,
nada. El `update` es **un comando** efímero con todos los módulos
(`-u m1,m2 --stop-after-init`) + restart después; en prod ofrece backup antes.
Sin tty solo informa, no aplica.

- Privados por `https`: necesitan `GITHUB_TOKEN` (por env, o menú 7 que lo guarda en
  `~/.config/omc/config.json` 0600, jamás en el proyecto); por `SSH` vale tu key, sin token.
  Ej: `addons/berisoft-arg/odoo-paintstore` con remoto `https://github.com/berisoft-arg/odoo-paintstore.git`.
- Después del `pull`, un `sync` respondiendo `no` correctamente no hace nada si no hay
  módulos nuevos (ya está todo descargado y anotado). Lo que sigue es:
  `docker compose restart odoo` + `omc update <modulo> --db <bd>` por cada módulo
  cambiado (los que eliminan archivos, primero).

**Aplicar cambios (post-pull) — errores comunes:**

- **Nunca** `docker compose exec odoo odoo -u <mod> ...`: el contenedor ya tiene Odoo
  sirviendo el 8069 y el proceso nuevo falla con `OSError: Address already in use`.
  El `-u` va siempre en contenedor **efímero**: `omc update <mod> --db <bd>`
  (usa `docker compose run --rm`, no toca el servicio en marcha).
  Alternativa con exec: parar primero (`compose stop odoo` → exec → `start odoo`), pero
  deja el servicio caído durante el update; con `omc update` nunca se cae.
- Si tocaste solo Python sin XML/modelos/datos, alcanza con
  `docker compose restart odoo`; con XML, vistas, modelos o `__manifest__` cambiado,
  el `omc update <mod> --db <bd>` es **obligatorio** (sin él Odoo sigue sirviendo lo viejo).

**Tests del módulo: siempre en copia dev primero** (`--test-enable` crea registros de
prueba en la BD indicada; en prod no se corre). Secuencia segura:

```bash
./scripts/backup.sh <bd_prod>
./scripts/restore.sh <bd_dev> backups/<full_reciente> --neutralizar   # copia de prueba
omc test <modulo> --db <bd_dev>        # tests acá (contenedor efímero)
omc update <modulo> --db <bd_prod>     # recién después, a prod
docker compose restart odoo
```

Directo a prod solo con backup hecho justo antes y el cambio ya probado en otro lado.

---

## 6. `omc addons` (referencia avanzada)

Todo lo de acá se usa desde el **menú opción 2** (bundle/lista + `sync`).
Esta sección es la referencia de los subcomandos directos (scripts, sin menú).

Dentro del proyecto (rama por defecto = la del `.env`), o desde afuera con `--proyecto`:

```bash
omc addons list-catalog [--org oca|adhoc|cybrosys|mates]
omc addons list-modules server-tools --odoo 18
omc addons add --repo server-tools --org oca --odoo 18 auditlog
omc addons bundle addons-bundle.json --odoo 18 [--retry]  # --retry: solo pendientes del intento anterior
omc addons status          # repos + presencia en odoo.conf
omc addons pull [--repo X] # git pull --ff-only de lo descargado
omc addons check-deps      # external_dependencies -> requirements-odoo.txt
omc addons deps [--fix]    # depends entre módulos (ok/base/mismo-repo/falta)
omc addons sync [--bundle X] [--yes] [--no-deploy] [--skip-install]
omc addons export-bundle [--salida F] [--force]
omc addons fix-paths       # migra symlinks legacy a addons_path
omc addons instalar        # solo instalador (bundle o lista), sin crear nada
```

(Cada proyecto trae además un stub `odoo-addons.py` que delega en `omc addons`.)

Notas:

- `add`/`bundle` validan que cada módulo exista en la rama (lo inexistente se omite y no se
  guarda), avisan en el acto si pide otro módulo ausente (nativos como `l10n_ar` no avisan)
  y actualizan `addons_path`.
- `deps` cruza el `depends` con lo descargado + repos clonados + nativos de
  `github.com/odoo/odoo/tree/<ver>/addons` (caché 30 días; manda sobre contenedor/lista).
  Si no está ahí, **no es nativo**: `ok`, `base`, `mismo-repo` (candidato a `--fix`)
  o `falta`, con comando exacto. Nativos = unión de árbol GitHub + contenedor +
  lista estática (si el API rate-limitea, avisa y degrada).
  Con contenedor apagado lo no descargado sale `base?` sin confirmar (sin sugerencias falsas).
  Lo que falta se busca en el catálogo vía API GitHub (caché en `~.cache`, respeta `GITHUB_TOKEN`)
  y sugiere el comando exacto; `--fix` lo trae solo. `--fix` hace loop (cadenas A→B→C).
  Si no está ni en el catálogo, pregunta: 1) dónde está (OCA/Ad Hoc del catálogo con
  lista y filtro, u Otro por URL), 2) token/org por API, 3) omitir.
- En la opción 2 del menú, tras descargar corre `deps` y ofrece traer faltantes.
  El perfil AdHoc trae solo `odoo-argentina-ce` (FE + IVA); el resto como módulos normales.
- `sync` ordena el círculo: instala → ofrece traer faltantes → **re-escribe `requirements-odoo.txt`
  con lo nuevo** → Dockerfile → build. Sin cambios, no pregunta rebuild.
- Si un nombre existe en varios orgs (ej `account-financial-tools` en OCA y AdHoc),
  manda tu `--org`.
- Tras `sparse-checkout add` se hace `reapply` para materializar el árbol.
- **OMC suma, no quita**: no existe comando para sacar módulos (se vetó a propósito).
  Para retirar uno a mano (con backup previo): 1) desinstalarlo en la BD (Apps),
  2) `rm -rf addons/<org>/<repo>`, 3) sacar su entrada de `addons/repos.json`,
  4) `omc addons fix-paths` (solo regenera el path), 5) restart. Nunca renombrar
  carpetas de módulos: `git mv` + commit + push + `pull` + `sync`.
- **`addons_path` es merge-only**: el regen suma paths de `repos.json` y conserva
  los extraños (clones a mano) con aviso; imprime diff. Lo no registrado igual
  conviene registrarlo (`add`) antes del próximo sync.
- **Bundle sin skips silenciosos**: entrada sin módulos avisa y queda en
  `addons/.bundle-pendientes.json`; `bundle --retry` reanuda; al final verifica
  que todo quedó visible en disco.
- **Cada operación mutante** (`sync`, `deps --fix`, `add`, `pull`, `bundle`, `update`)
  guarda snapshot en `backups/.omc-snap/<fecha>/` (restore: `cp` de vuelta) y
  escribe historial append-only en `<datos>/.omc-historial/<proyecto>.log`
  (`<datos>` = `OMC_HOME`, o `~/odoo-manager-compose`, o `/opt/omc`, o
  `~/.local/share/omc` como fallback; ver con `tail`). Incluye comando,
  respuestas a prompts y snapshots.
- **Todo pull deja una línea** (`repo: viejo..nuevo (N commits)` o `(sin cambios)`):
  `add`/`sync` actualizan solos los clones existentes (con o sin tty) y anotan
  el SHA; lo hecho con `git` pelado afuera no deja rastro en ningún lado
  (trabajá vía OMC, o commiteá + `pull` para que quede registrado).
- **Guards antes del rebuild**: módulos registrados sin descargar piden confirmar;
  clon con cambios sin commitear avisa antes del `sparse-checkout`;
  instalados en BD sin manifest visible bloquean con alerta. `repos.json`
  corrupto aborta (restaurar desde el snapshot).
- **Recuperación si Odoo no ve módulos** (paths/BD): 1) verificar `addons_path`
  trae el repo + clon en disco, 2) registrar si falta (`add`), 3) restart,
  4) Apps → Update Apps List, 5) Upgrade/instalar. Los estados `uninstallable`
  no se revierten solos: requieren install/upgrade explícito (`-i`/`-u`).

---

## 7. Post-despliegue: sync y configuradores

### 7.1 sync (Odoo ya corriendo)

Es la **opción 2 del menú**. Avanzado sin menú:

```bash
cd /opt/mi-proyecto
omc addons sync                              # instalador + deps + rebuild
omc addons sync --bundle addons-bundle.json
omc addons sync --yes / --no-deploy / --skip-install
```

Ofrece el instalador del inicio (bundle o lista), reporte enfocado en lo nuevo,
y UN menú aplicar-todo (Dockerfile si hace falta, rebuild si cambió algo, si no restart).
Tras descargar y antes de deps, ofrece **git pull de repos instalados**
(default no; selector con "todos"): trae actualizaciones para que deps las vea
en el mismo ciclo, con el menú de aplicación del §5.8 (restart / `-u` multi /
rebuild / sync / nada). Sin tty se saltea.
Antes de aplicar, si `queue_job` (OCA) está descargado deja su config en `odoo.conf`
(`server_wide_modules` con queue_job + `[queue_job] channels = root:2`, fusionando
sin pisar; avisa si `workers = 0` porque el runner no arranca). Vale al instalar
por cualquier vía (opción 2, `add`, `bundle`, sync, crear con flags).
Auto-genera `addons-bundle.json` si falta y auto-actualiza el helper viejo del proyecto.
Si lo corres fuera del proyecto, te dice a cuál entrar (`cd <proyecto>` o `--proyecto`).
Al final resume módulos no descargados y repos con drift (remoto avanzado desde
el SHA fijado: `omc addons pull` actualiza). Cada repo guarda su `sha` en
`addons/repos.json` (y en el bundle exportado) para reproducibilidad.

### 7.2 Configurar web después (nginx + certbot)

Es la **opción 4 del menú** (pide dominio/email). Avanzado sin menú:

```bash
omc web --proyecto . --dominio odoo.midominio.com --email yo@midominio.com [--staging]
# o interactivo: omc web --proyecto .   (pide dominio/email)
```

Escribe `nginx.conf` (día 1: solo HTTP + challenge certbot, sitio `odoo.conf`),
agrega nginx+certbot al compose (odoo → `expose`), pone
`proxy_mode = True` y guarda dominio/email en `.env`. Idempotente. Al final ofrece
**¿Obtener certificado y activar HTTPS ahora?**: levanta nginx, corre certonly para
dominio + www, reemplaza `nginx.conf` por la estructura final y recarga.

> Equivale a tu `certbot --nginx` manual, pero containerizado: en vez del plugin
> nginx del host se usa `certbot/certbot` con webroot (el nginx también corre en
> compose, no en el host). El certificado cubre **ambos nombres** (apex + www),
> igual que validás a mano, y `renew` los renueva juntos. A mano:

```bash
docker compose up -d
docker compose run --rm certbot certonly --webroot -w /var/www/certbot \
  --email YO --agree-tos --no-eff-email -d DOMINIO -d www.DOMINIO
# reemplazar nginx/nginx.conf por la estructura HTTPS (ver abajo) y:
docker compose exec nginx nginx -s reload
```

> El servicio `certbot` lleva `profiles: ["certbot"]`: `up -d` no lo levanta
> (antes quedaba caído con `unrecognized arguments: sleep infinity`, porque el
> `ENTRYPOINT` de la imagen es el binario `certbot`); solo se usa a demanda
> con `run --rm`.

Estructura final (`nginx/nginx.conf` → sitio `odoo.conf`): 3 bloques —
HTTP→HTTPS (ambos dominios), www→apex en 443, y principal con HSTS,
`/web/database/manager` → 404, `/websocket` → `odoo:8072`,
`/` → `odoo:8069` (timeouts 36000s, `client_max_body_size 10240m`).
Compresión gzip en `nginx/gzip.conf` (se monta en `conf.d`, contexto http:
nivel 6, buffers 16 8k, tipos texto/json/js/xml/imágenes).

Sin dominio no hay certbot: queda prod directo (el asistente lo normaliza con aviso).

### 7.3 Proxy multinstancia (nginx compartido por subdominio)

Un solo publicador 80/443 por host para N proyectos prod con dominio. Es la
**opción 11 del menú**. Avanzado sin menú:

```bash
omc proxy init                                   # crea /opt/proxy + red omc-proxy + levanta nginx
omc web --proxy --proyecto /opt/tienda --dominio tienda.com --email yo@x.com [--staging]
omc web --standalone --proyecto /opt/tienda --dominio ...   # nginx propio (un solo HTTPS por host)
# o interactivo: omc web --proyecto .   (pregunta modo; default proxy si está
# inicializado, si no standalone; staging: ENTER=no=cert real trusted)
# Si elegís proxy sin proxy inicializado, el menú ofrece inicializarlo.
```

Cómo funciona: `omc proxy init` (idempotente) genera el proyecto `proxy`
(`ENTORNO=infraestructura`, visible en `list`/`doctor`/monitor), crea la red
externa `omc-proxy` y levanta nginx. `omc web --proxy` conecta el sitio:
`container_name <proyecto>-odoo` (DNS estable entre composes) + red `omc-proxy`
+ `ports` → `expose` + `proxy_mode`, escribe el site día-1 en
`proxy/conf.d/<dominio>.conf`, valida con `nginx -t`, recarga, corre certonly
**central** (apex + www) y deja el site HTTPS. Si el cert ya existe y no es
staging, lo conserva sin re-emitir. Al activar HTTPS en real, OMC ofrece programar
el renew semanal en tu cron (ruta absoluta, `--quiet`); si no hay tty o no hay
binario `crontab`, imprime la línea para pegar a mano. Renovar todo (cron semanal en host: `0 3 * * 0`):

```bash
cd /opt/proxy && docker compose run --rm certbot renew --quiet && docker compose exec nginx nginx -s reload
```

Reglas duras (fallan limpio, sin escribir a medias):

- Sin proxy inicializado: en menú se ofrece `¿Inicializar proxy central ahora?` (con `--no-input` aborta con `corre omc proxy init primero`).
- Proyecto con nginx local: quitarlo o usar `--standalone` (un solo 80/443 por host).
- 80/443 ocupados (traefik u otro nginx): el proxy no levanta; liberar o no usar proxy.
- El sitio odoo se levanta **antes** del primer reload (así el site responde
  de entrada). Después, un backend caído solo tira su propio site (5xx):
  los upstreams se resuelven por request y el reload nunca voltea al resto.
  Cada site proxy usa **resolver dinámico** sin `upstream` estático (uno por `conf.d/<dominio>.conf`):

  ```nginx
  resolver 127.0.0.11 valid=10s;   # DNS embebido Docker
  set $up tienda-odoo:8069;
  proxy_pass http://$up;           # resuelve por request, valid 10s
  ```

  vs clásico con `upstream odoo { server odoo:8069; }` (global, resuelve al cargar).

### 7.4 Tutorial: dos subdominios con HTTPS en un host

Ejemplo: `tienda.com` + `app.tienda.com` en el mismo VPS, cada uno un proyecto
prod. Bloques copiables por paso.

Paso 0 — DNS primero (sin esto nada anda): registros A de `tienda.com`,
`www.tienda.com`, `app.tienda.com` y `www.app.tienda.com` apuntando a la IP
del VPS, con puertos 80/443 alcanzables. Verificar antes de seguir:

```bash
dig +short tienda.com; dig +short app.tienda.com
```

Paso 1 — proxy central (una sola vez por host):

```bash
omc proxy init   # red omc-proxy + nginx en 80/443 (esperado: "nginx escuchando")
```

Paso 2 — proyectos: dos prod ya creados (`/opt/tienda`, `/opt/app`) o crearlos
con la opción 1 del menú.

Paso 3 — primer site con staging (para no quemar límites de Let's Encrypt
probando):

```bash
omc web --proxy --proyecto /opt/tienda --dominio tienda.com --email yo@x.com --staging
```

Paso 4 — repetir en real (o ir directo en real si el DNS ya estaba):

```bash
omc web --proxy --proyecto /opt/tienda --dominio tienda.com --email yo@x.com
```

Paso 5 — segundo subdominio (el proxy ya existe: solo suma el site):

```bash
omc web --proxy --proyecto /opt/app --dominio app.tienda.com --email yo@x.com
```

Paso 6 — verificar:

```bash
curl -sI https://tienda.com | head -1        # esperado: HTTP/2 200 (o 303 de Odoo)
curl -sI https://app.tienda.com | head -1
omc list   # ambos proyectos con su DOMINIO
```

Paso 7 — mantenimiento: renew centralizado (ver cron semanal en §7.3). **Baja de
un site**: `rm /opt/proxy/conf.d/<dominio>.conf` + `docker compose exec nginx
nginx -s reload` en `/opt/proxy` + `docker compose run --rm certbot delete
--cert-name <dominio>` (si no, renew sigue intentando un dominio que ya no apunta).
Nota: si un odoo está caído, solo su site devuelve 5xx; el reload y el resto
siguen sanos (upstreams por variable, sin bloques estáticos).

Si algo falla (DNS, 80 ocupado, cert fallido que deja día-1 HTTP): ver §12.

### 7.5 Configurar rclone después (Backblaze B2 / Google Drive)

Es la **opción 5 del menú**. Avanzado sin menú:

```bash
omc rclone --proyecto . [--rclone-remote gdrive]
```

Crea `scripts/rclone.conf`, ofrece correr `rclone config` guiado y verifica el remote.
Sin rclone instalado indica cómo instalarlo. Guarda el remote en `.env`. OMC usa
rclone solo como transporte: funciona con **cualquier remote** rclone (B2, S3,
Drive, SFTP…), no hace falta cambiar scripts.

**Recomendado: Backblaze B2** (clave fija, sin OAuth, no vence). Google Drive
funciona, pero su OAuth es engorroso (consentimiento "app", y en modo *Testing*
el refresh token caduca a los 7 días; hay que publicarla a Producción).

#### Backblaze B2 (recomendado, sin OAuth)

1. Crear cuenta en Backblaze B2 (10 GB gratis).
2. **Buckets → Create a Bucket**: nombre único (ej. `odoo17`), **Private**,
   Object Lock deshabilitado (si no, la rotación no puede borrar viejos).
3. **Application Keys → Add a New Application Key**: acceso al bucket, Read and
   Write. Copiar `keyID` y `applicationKey` (la key se muestra una sola vez).
4. Configurar el remote en el VPS (usa el contenedor rclone, no hace falta
   instalar rclone en el host):

```bash
cd /opt/<proyecto>
docker compose --profile backup run --rm -it rclone config
# n (new remote) → nombre: gdrive (o el de RCLONE_REMOTE)
# Storage: b2
# account: <keyID>
# key: <applicationKey>
# hard_delete: (Enter = false)
# n (advanced) → y → q
```

5. Probar y hacer un backup real:

```bash
docker compose --profile backup run --rm rclone lsd gdrive:
./scripts/backup.sh <bd>   # debe terminar con "Subida OK"
```

Notas B2: la key es estática (no vence). El path queda `remote:<bucket>/<proyecto>/`
(el script sube a `$RCLONE_REMOTE:{{PROYECTO}}/`, así que el nombre del bucket debe
coincidir con lo que espera esa ruta; lo más simple es nombrar el bucket como el
proyecto, ej. `odoo17`, y el remote como `gdrive`). No pegues keys en chats.

#### Google Drive (alternativa)

Flujo `rclone config` → tipo `drive` (OAuth por navegador). Si la app OAuth en
GCP queda en *Testing*, el refresh token vence a los 7 días: publicala a
*In production* (OAuth consent screen) para que no caduque. Reautorizar un token
vencido: `rclone config reconnect gdrive:` (o menú 5 / `omc rclone`).

### 7.6 Desarrollo (IDE + navegador) — opción 13

Es la **opción 13 del menú** (submenú Dev). Avanzado sin menú:

```bash
omc dev --proyecto .                          # abre submenú interactivo
omc dev --proyecto . --ide codium             # genera .vscode + opencode.json (solo dev)
omc dev --proyecto . --ide vscode --instalar  # genera + instala extensiones (solo dev)
omc dev --proyecto . --force --ide codium     # en VPS prod: solo opencode.json terminal (sin .vscode/IDE)
omc ide --proyecto . --ide auto --solo-generar
omc crear --ide codium   # o --ide vscode|auto|none (none por defecto; solo dev, en prod usar --force para opencode terminal)
```

Qué hace `Configurar VS Code / Codium`: genera `.vscode/{settings,extensions,launch,tasks}.json`
desde `vscode-*.json.tpl` + `opencode.json` en raíz desde `opencode.json.tpl` (`$schema` `opencode.ai/config.json`, `instructions ["AGENTS.md"]`) con merge no destructivo (`.bak`, jsonc `//`, shallow listas sin dup). Solo en dev local (por proyecto); en prod VPS nunca genera `.vscode` ni instala extensiones — con `--force` genera **solo `opencode.json` en modo terminal** (sin IDE/extensión, advertencia). `settings` con `extraPaths` a `addons/`, `launch` F5 attach debugpy `5678`, `tasks` para `omc doctor/update/test/logs`. `opencode.json` con `AGENTS.md`, atajos `Ctrl+Esc` split / `Ctrl+Shift+Esc` nueva. Si hay `codium`/`code` y se elige instalar (solo dev), corre `codium --install-extension` para `anomalyco.opencode` (recomendado siempre, primero) + `ms-python.python`, `pylance`, `ruff`, `vscode-json`, `vscode-docker`, `vscode-odoo` (Codium usa open-vsx equivalentes).

```bash
opencode              # TUI: en terminal integrado instala extensión anomalyco.opencode auto (Ctrl+Esc split)
code --install-extension anomalyco.opencode --force  # o codium --install-extension anomalyco.opencode
```

**Navegador:** `My Odoo Webkit` (principal, v1.3.0, 76 usuarios) — https://chromewebstore.google.com/detail/my-odoo-webkit/fdohfkgekkoehlofibieijojjcmlbdok?hl=es
Model inspector (modelo/ID/vista/action/XMLID/context/domain), record viewer (JSON-RPC), field explorer
(type/label/relation), ORM snippets (browse/search/create/write/unlink), shell commands. Alternativas:
Odoo Toolbox y Odoo Debug (`Ctrl+.`).

Regenerar `AGENTS.md`: re-renderiza la plantilla con `PROYECTO/ODOO_VERSION/MAILPIT_PORT` + secciones IDE (`codium`/`code` + `anomalyco.opencode`) y Navegador (My Odoo Webkit).

---

## 8. Dependencias externas y Dockerfile

`check-deps` lee `external_dependencies` (python/bin) de cada `__manifest__.py` +
`requirements.txt` de módulos y repos (alias `OpenSSL→pyOpenSSL`, match de URLs git).
Genera `requirements-odoo.txt` pineado (ej AdHoc: `pyOpenSSL`,
`git+https://github.com/filoquin/pyafipws.git@py3k`, `pysimplesoap~=1.8.22`).

Dockerfile resultante (pip con `--break-system-packages`, git por apt) y nombres PyPI
normalizados (`OpenSSL`→`pyOpenSSL`; URLs git intactas).

```dockerfile
FROM odoo:18
USER root
# Sistema SIEMPRE antes del pip: git (URLs git+https) + localización (ej python3-m2crypto)
RUN apt-get update && apt-get install -y --no-install-recommends git python3-m2crypto && rm -rf /var/lib/apt/lists/*
COPY requirements-odoo.txt /tmp/requirements-odoo.txt
RUN pip install --no-cache-dir --break-system-packages -r /tmp/requirements-odoo.txt
# + SECLEVEL=1 y cache pyafipws si hay localización
USER odoo
```

- `--break-system-packages`: exigido por Debian 12 (PEP 668).
- `git` por apt: necesario para dependencias `git+https`.
- Binarios de sistema se listan para agregar al `apt-get`.

---

## 9. Prod: nginx, HTTPS, backups y recursos

### 9.1 HTTPS (prod con dominio)

Ver §7.2. Al activar HTTPS en real, OMC ofrece programar el renew semanal en tu cron
(si no, imprime la línea para pegarla a mano). Renovar a mano (cron semanal en host: `0 3 * * 0`):

```bash
docker compose run --rm certbot renew --quiet && docker compose exec nginx nginx -s reload
```

### 9.2 Backups y restore (+ Drive/B2) [solo prod: dev no lleva scripts]

```bash
./scripts/backup.sh <nombre_bd>   # dump -Fc + filestore, rotación day1..day7 + copia dominical, validado
./scripts/restore.sh             # 100% guiado: local o Drive, doble confirmación, verifica
# restore.sh acepta full_backup_*.tar.gz, *.dump sueltos (+ filestore*.tgz hermano)
# o carpeta con db.dump (+ filestore.tgz): ej ./scripts/restore.sh paintershop backups/manual
# Avanzado: `omc restore --proyecto <ruta> --db <bd> --archivo <ruta> [--drive|--local]`.
# El filestore se valida antes de borrar (debe traer filestore/<bd>/...; sin prefijo
# se auto-ubica con aviso, ilegible/vacío aborta sin tocar nada) y se cuenta al final.
# Retención: 7 diarios (day1..day7) + 4 domingos (week0..week3, local y Drive).
# Probá el restore cada tanto en una BD de prueba: backup sin restore testeado no es backup.
# Sin BD, backup.sh lista y eliges. Respalda rclone.conf en backups/.
# restore.sh levanta db solo si hace falta (sirve en servidor nuevo) y acepta
# backups de instalaciones desde fuente: si no puede DROP+CREATE, restaura con
# pg_restore --clean --if-exists sobre la BD existente.
# El .gitignore generado ignora .env (secrets) + backups/, letsencrypt/, certbot-www/ y
# scripts/rclone.conf: los tokens nunca se commitean por default (.env.ejemplo sí se commitea).
# Rclone: host si está, si no el servicio `rclone` del compose (perfil backup).
# Rclone sale del compose (servicio `rclone`, perfil `backup`): **nada que instalar en host**.
# Menú 5 lo configura (incluso dentro del servicio) y verifica el remote.
# Rclone es opcional: sin remote válido el backup local queda bien igual (rc 1 visible
# con resumen + ESC para leerlo); `./scripts/backup.sh <bd> --sin-rclone` saltea Drive.
# Neutralizar (solo dev): `./scripts/restore.sh <bd> <tgz> --neutralizar`
# apaga crons y mail en la BD restaurada. Sin flag pregunta (default NO).
# Avanzado: `omc restore --proyecto <ruta> --neutralizar`.
# Checklist post-restore (BD migrada de otro lado):
# 1) llevar BD + filestore juntos (el filestore vive en el volumen, no en Postgres).
# 2) ante la duda, verificar en la fuente: psql -c "SELECT count(*) FROM ir_attachment
#    WHERE url LIKE '%asset_styles_company_report%';" — si da 0 ahí, nunca estuvo.
# 3) si un reporte sale roto: ./scripts/restore.sh <bd> <origen> --update-web
#    (o a mano: docker compose exec odoo odoo -d <bd> -u web --stop-after-init
#    + regenerar assets compilados). Avanzado: `omc restore --update-web`.
# Cron: 0 3 * * * cd /ruta/<proyecto> && ./scripts/backup.sh <bd> >> backups/cron.log 2>&1
```

### 9.3 Recursos y Postgres

Límites `deploy.resources` en compose (editables vía `ODOO_CPUS/MEM`, `DB_CPUS/MEM` en `.env`)
y tuning Postgres (`PG_*` en `.env`, aplicado como `command:` al contenedor db).
En prod pregunta **vCPUs y RAM del VPS** (sugiere lo local) y reparte: sistema+nginx fijos,
odoo ~70%CPU/62%RAM, db resto; PG 20%/50% (shared topado al 60% del límite del
contenedor db para no OOMear en VPS chicos) y workers `min(2CPU+1, RAM_odoo/1GB)`
(tope 16: cada worker reserva ~1GB para requests pesados; en `.env` queda `VPS_*`).
`odoo.conf` lleva los límites escalados: `limit_memory_soft` = RAM_odoo/(workers+2)
(cron + longpolling incluidos; piso 256MB), `limit_memory_hard` = max(soft×1.25, 768MB)
(regla foro Odoo "Server specifications": 1 worker ~= 6 usuarios concurrentes;
el piso de 768MB cubre reportes/exportaciones grandes).
Avanzado sin menú: `--vcpus`, `--ram-gb`, `--odoo-cpus/mem`, `--db-cpus/mem`.

### 9.4 Duplicar instancia (módulos + datos)

Duplicar = **bundle** (qué código) + **backup/restore** (qué datos). Son dos piezas separadas:

**1) Extraer el bundle (código).** El `.json` con org/repo/módulos (+ `branch` si no
es la default, + `url` si es custom) se mantiene solo: cada descarga (opción 2) y
cada sync fusiona lo nuevo en `addons-bundle.json` **sin borrar tus entradas
manuales** (si no existe, lo crea). A mano (avanzado sin menú):
`omc addons export-bundle` (respeta `--salida F`, `--force` para sobrescribir).

**2) Backup (datos).** `./scripts/backup.sh <bd>` (o menú opción 8): dump `-Fc` +
filestore en `backups/full_backup_<bd>_dayN.tar.gz` (+ Drive si hay rclone).

**3) Instancia nueva.** Crear el proyecto (menú opción 1), copiarle el bundle y el tgz:

```bash
# código: menú opción 2 → Plantilla bundle (addons-bundle.json)
# o avanzado: omc addons bundle /ruta/al-bundle.json --odoo 17
# datos: cp full_backup_<bd>_dayN.tar.gz <nuevo>/backups/ && menú opción 9
```

**4) Llevar el bundle a otro servidor.** El json es texto plano y chico; desde
tu instancia local de pruebas al destino (VPS):

```bash
scp ~/odoo-manager-compose/mi-proyecto/addons-bundle.json usuario@vps:/opt/nuevo-proyecto/
# datos, si duplicas todo: scp backups/full_backup_<bd>_dayN.tar.gz usuario@vps:/opt/nuevo-proyecto/backups/
```

En el destino, menú opción 2 → Plantilla bundle: la pregunta de ruta acepta el
default (`addons-bundle.json` en la raíz del proyecto) o cualquier ruta absoluta
(ej. `~/bundles/tienda.json`) sin pisar nada. Si versionás el proyecto en git,
commitear el bundle es la vía más repetible.

**5) Restore (datos).** Menú opción 9 o `./scripts/restore.sh`: lista tgz, dumps sueltos o carpetas
(locales o Drive), doble confirmación, para odoo, recrea la BD (`DROP+CREATE`;
si no puede, `--clean --if-exists`, útil con backups de instalaciones desde fuente),
restaura filestore y levanta.

**Límites del bundle:** solo cubre repos de `addons/repos.json` (OCA/AdHoc/terceros/URLs).
Lo propio (`addons/custom/`, tu código) **no** va en el json: se copia por git o archivos.
Si la instancia es AR, aplicar opción 3 (localización) en la nueva también
(`localizacion.json` + Dockerfile + parámetros no viajan en el bundle).

### 9.5 Migrar instancia a otro VPS (paquete completo)

Un solo comando para copiar una instancia (código + datos) a otro host, sin tocar
volúmenes nombrados. Es la **opción 12 del menú**. Avanzado sin menú:

```bash
omc migrar-vps                          # un proyecto (elige del menú)
omc migrar-vps --proyecto /opt/tienda   # ese proyecto
omc migrar-vps --todo                   # todos los prod del host (proxy excluido)
omc migrar-vps --todo --consistente     # para db también (corte total, más consistente)
```

Qué hace: `stop odoo` (o `stop db` si `--consistente`), lista BDs vía `psql`,
actualiza `addons-bundle.json`, corre `backup.sh` por BD, `start odoo`,
empaqueta `migrar_<host>_<ts>.tar.gz` en `$OMC_PROJECTS` con `full_backup_*` +
`addons-bundle.json` + `.env` + `repos.json` + `odoo.conf` + `MANIFEST.json`
(host/fecha/sha de cada tar). Solo `prod` con `scripts/backup.sh`; `proxy` nunca entra.
Con rclone listo, pregunta `¿Subir el paquete a Drive?` (default sí) y lo sube a
`<remote>:<proyecto>/` junto a los backups; sin tty solo informa la ruta.

Restaurar en destino: descomprimir en `$OMC_PROJECTS` y por cada proyecto
`./scripts/restore.sh <bd> <tgz>` (o menú 9). Ver también §9.2.

---

## 10. Puertos y múltiples instancias

Cada proyecto usa dos puertos host configurables (`ODOO_PORT → 8069`,
`ODOO_GEVENT_PORT → 8072`), guardados en `.env`. En prod standalone se publican
ambos; con nginx/proxy solo `expose`. Ver ocupados:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

---

## 11. Docker útil

```bash
docker compose up -d --build
docker compose logs -f odoo
docker compose restart odoo
docker compose stop / down        # down -v BORRA la BD
docker compose exec db pg_dump -U odoo postgres > backup.sql
```

---

## 12. Solución de problemas

| Síntoma | Causa | Fix |
|---|---|---|
| `Bind 0.0.0.0:8072 failed: port is already allocated` | Otro proyecto usa ese puerto host (dev o prod) | El asistente valida y asigna libres (`ODOO_GEVENT_PORT`); ver `docker ps` |
| `invalid addons directory '/mnt/extra-addons'` | `addons/` vacío | Inofensivo; desaparece al agregar módulos |
| `missing --http-interface` (Odoo 19) | Aviso, default cambia en 20.0 | `http_interface = 0.0.0.0` en plantilla |
| `pysimplesoap` 1.8.14 vs `pyafipws` (quiere `==1.8.22`) | Requirements de Codize pinean `stable_py3k` (viejo) | El asistente fuerza `pysimplesoap==1.8.22` si hay pyafipws; regenera con `check-deps` |
| `cron connection already closed` / `Unexpected indentation` | Arranque inicial / RST | Inofensivo si la web carga |
| `sync`: no estás en un proyecto | Se corrió desde el dir del código (repo) | `cd /opt/<proyecto>` o `--proyecto <ruta>` |
| git pide `Username/Password` en loop (o `Authentication failed`) | Privado sin token válido (o expirado/sin scope) | Menú 7 (validar token, scope `repo`/Contents, org = tu usuario) o `export GITHUB_TOKEN=...`; git ya no pregunta, falla rápido con el motivo |
| Módulo NO existe en repo@rama | Nombre mal o sin esa rama (u org equivocado) | Se omite sin guardar; re-listar (el `--org` manda) |
| Deploy "colgado" | Primer build tarda (pull + pip) sin salida | Progreso ahora en vivo; esperar o revisar `docker ps` |
| Proxy no levanta: `Bind 0.0.0.0:80/443 failed` | Otro publicador (traefik, otro nginx) | Un solo 80/443 por host: liberar o no usar proxy |
| Un site en 502, el resto OK | Su odoo caído | Aislamiento por diseño (resolver+variable): levantar ese proyecto, el proxy no se toca |
| Cert fallido en `web --proxy` | DNS o puerto 80 | Queda día-1 HTTP; reintentar cuando resuelva (con `--staging` primero si dudás) |
| Elegí proxy (multiinstancia) y volvió al menú | Faltaba `omc proxy init` | El menú lo ofrece e inicializa; en `--no-input` aborta con la instrucción |

Filas ya resueltas en plantillas/código (pg `-d postgres`, `cron_name`, PEP 668,
git por apt, `odoo.conf` sin `:ro`, sin `logfile` en 19): ver [CHANGELOG.md](CHANGELOG.md).

---

## 13. Dónde vive

Los proyectos se crean en `/opt/<nombre>` (ej. `/opt/mi_proyecto`) por convención Odoo (`/opt/odoo`). Ver `omc crear --salida` para otra ruta.

---

## 14. Monitor web (`src/omc/monitor/app.py`, Flask, SOLO lectura)

Desde el **menú opción 6**: muestra la URL, el puerto y el token **reales del
servicio** (leídos del unit systemd; si no hay servicio, los pide) y después
ofrece frente/fondo/persistente/stop. La URL y el token **solo** se muestran acá,
nunca en el arranque ni en el resumen del deploy (ahí solo se indica dónde verlos).
Tras mostrar el token espera `ESC` para seguir (copialo tranquilo; `Enter` no avanza).
`Instalar servicio persistente` genera el unit systemd de usuario y lo habilita
(sobrevive cierre de SSH y reboot; pide `linger` con sudo una sola vez) para
guardarlo como favorito del navegador. Sin servicio, frente/fondo mueren al
cerrar la sesión o reiniciar.
Avanzado sin menú:

```bash
omc-monitor                                  # http://127.0.0.1:8765 (token en consola)
omc-monitor --port 8765 --token MI_TOKEN_LARGO
omc-monitor --port 8765 --fondo              # fondo, libera la terminal
omc-monitor --estado                         # ver si corre
omc-monitor --stop                           # detenerlo
```
El menú 6 del asistente (`omc` sin args) es la vía normal; lo de arriba son atajos directos.

Acceso remoto, de más a menos seguro:

1. **Túnel SSH (recomendado)**: el monitor queda en `127.0.0.1` y entrás por
   `ssh -L 8765:localhost:8765 usuario@vps`, abriendo `http://localhost:8765`
   (el token se pide igual). Nada expuesto a internet.
2. **Detrás de nginx con HTTPS**: reverse-proxy a `127.0.0.1:8765` con TLS.
3. **Directo `0.0.0.0` (último recurso)**: solo con token largo, sabiendo que el
   token viaja en claro sin TLS:
```bash
# o env: ODOO_WEB_TOKEN=... omc-monitor --host 0.0.0.0
omc-monitor --host 0.0.0.0 --token MI_TOKEN_LARGO  # nunca sin token ni sin TLS
```

- Pestañas: **Proyectos** (versión, puerto, dominio, `x/y en marcha` + visor de logs por
  servicio con auto-refresh) y **Contenedores** (`docker ps` global con auto-refresh).
- Una sola landing **Odoo Manager Compose — Monitor**: proyectos + contenedores + logs
  (sin pestañas). Tema claro/oscuro estilo docs Bootstrap (header morado `#712CF9`;
  claro fondo blanco, oscuro `#212529`) con selector Claro/Oscuro/Auto (icono sol/luna,
  sigue al sistema en Auto).
- **Métricas** por proyecto (auto 20s, todo solo-lectura): conexiones PG vs `max_connections`,
  lentas >5s, bloqueos, tamaño por BD + crecimiento ~24h (historial local), cron activos por BD,
  CPU/RAM por contenedor (`docker stats`), disco + backups, último backup (fecha/tamaño/db.dump),
  días de SSL, **AFIP WSAA por BD** (alias/CUIT/tipo, `notAfter` y días restantes con `ok`/`warn ≤30`/`critical ≤7`/`vencido`) y 5xx recientes de nginx. La password de PG nunca sale del servidor.
- A propósito sin crear/editar/borrar nada: mantiene el espíritu del asistente de terminal.

---

## 15. Instalación (venv, sin Docker)

```bash
pipx install odoo-manager-compose
# o (pip ≥23.1; con pip 22 de Ubuntu 22.04 / Python 3.10: sin --break)
pip install odoo-manager-compose --break-system-packages
omc --version  # abre el menú 1-13
```

### 15.1 Global para root + cualquier usuario (VPS con root y admin Odoo)

`pipx` deja `omc` en `~/.local/bin` (solo lo ve quien instaló: `root` en `/` da
`command 'omc' not found`). `sudo pip --break` lo deja en `/usr/local/bin`
(lo ven todos, como `rocketdoo` con `pip solo`). Ambas vías son oficiales:

```bash
# A) pipx global (aislado, recomendado): venv en /opt/pipx, bin en /usr/local/bin
sudo PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install --global odoo-manager-compose
# B) pip global (como rocketdoo): system-wide, sin venv (pip 22: sin --break)
sudo pip install odoo-manager-compose --break-system-packages  # -> /usr/local/bin/omc
# C) sin reinstalar (usa tu pipx actual de ~/.local): symlink global one-liner
sudo ln -sf /home/<admin>/.local/bin/omc /usr/local/bin/omc
sudo ln -sf /home/<admin>/.local/bin/omc-monitor /usr/local/bin/omc-monitor
# D) por usuario (sin sudo global): pipx ensurepath + relogin
pipx ensurepath && exec $SHELL -l  # añade ~/.local/bin al PATH
```

Verificación (desde `/`, `/opt`, `/home`, como root y como admin):

```bash
which omc  # esperado: /usr/local/bin/omc (global) o ~/.local/bin/omc (por usuario)
omc --version  # 1.5.5
```

> `omc` funciona desde cualquier directorio; los proyectos siempre van a
> `/opt/<nombre>` (`$OMC_PROJECTS`, default `/opt`), nunca al `cwd`.
> Si `omc sync` dice `no veo ./addons`, pasá `--proyecto /opt/mi_proyecto`.

Para desarrollo:

```bash
pip install -e .            # editable: los cambios en src/ aplican al acto
omc                # abre el menú: todo se elige ahí (crear, sync, localizar, ...,
                   # web, rclone, monitor, github, backup, restore, migrar, dev; 0 = salir)
```

Diagnóstico directo (atajos sin menú):

```bash
omc list           # lista instancias en la raíz de proyectos ($OMC_PROJECTS, default /opt)
omc list --json    # salida máquina (agentes/CI)
omc doctor         # valida compose/conf/addons/.env por instancia (exit 2 si hay errores)
omc doctor --json  # salida máquina (agentes/CI)
omc doctor --fix   # repara addons_path si hace falta
```

Ciclo corto por proyecto (avanzado sin menú, ideal agentes):

```bash
omc logs [--servicio odoo] [--tail 200]   # follow (Ctrl+C sale)
omc update <modulo> [--db <bd>]           # -u en contenedor efímero + restart
omc test <modulo> [--db <bd>]             # --test-enable en contenedor efímero
```

En venv aislado manual:

```bash
python3 -m venv ~/.venv/omc
~/.venv/omc/bin/pip install odoo-manager-compose
ln -sf ~/.venv/omc/bin/omc ~/.local/bin/omc
ln -sf ~/.venv/omc/bin/omc-monitor ~/.local/bin/omc-monitor
```

Los paquetes de migración OCA (`odoo-module-migrator`, `openupgradelib`) no se
preinstalan: `omc migrar` ofrece bajarlos con pip si faltan (con `--yes`, solos).

Sin imagen Docker: `omc` corre nativo y controla el Docker del host para los proyectos.

**Actualizar:** `pipx upgrade odoo-manager-compose` o `pip install --upgrade odoo-manager-compose`. **Licencia:** AGPL-3.0 (`LICENSE` en el repo).

### 15.2 En WSL2 (Windows)

Todo se hace en ext4 de WSL (`~` para el repo); nada en `/mnt/c` (lento y con problemas
de permisos para Docker, git y Odoo).

**Recursos:** asignarle a WSL2 la mitad de la RAM y los CPUs del equipo
(piso 4GB/2CPU) vía `%USERPROFILE%\.wslconfig`, más `wsl --shutdown`.

**Convención `/opt` (igual que en VPS Linux):** los proyectos van a
`/opt/<nombre>` (default, sin variables). Una sola vez con sudo, después
no se necesita más:

```bash
sudo mkdir -p /opt && sudo chown $(id -u):$(id -g) /opt
```

**Docker** (origen único oficial, como exige OMC): `docker-ce` + plugin compose
v2 dentro de Ubuntu-WSL, usuario en el grupo `docker`, y `docker compose version`
tiene que decir v2.x.

**OMC** (terminal de Ubuntu-WSL):

```bash
sudo apt update && sudo apt install -y python3-pip pipx git
git config --global core.autocrlf false   # ANTES de clonar: un CRLF rompe los .sh/.tpl
git clone https://github.com/berisoft-arg/odoo-manager-compose.git ~/odoo-manager-compose
pipx install odoo-manager-compose && pipx ensurepath  # reabrir terminal; o pip con --break (PEP 668)
echo 'export GITHUB_TOKEN=github_pat_...' >> ~/.bashrc  # privados; nunca se commitea
echo "export ODOO_ADMIN_PASSWORD='un-master-seguro'" >> ~/.bashrc  # evita el default 'admin' (ver gotchas)
source ~/.bashrc
```

**Verificación:**

```bash
which omc && omc --version  # ~/.local/bin/omc, 1.5.5
cd ~/odoo-manager-compose
python3 -m pytest tests/ -q  # esperado: 258 passed
omc crear --version 18 --entorno dev --nombre odoo18  # prueba en /opt/odoo18
```

Para comprobar que escribe en `/opt`, crear un proyecto `prueba`
por menú (opción 1) y verlo en `/opt/prueba`. Se borra así (con
`down -v` primero para no dejar contenedores ni volúmenes huérfanos):

```bash
cd /opt/prueba && docker compose down -v && cd .. && sudo rm -rf prueba
```

Desde Windows se abre `http://localhost:<puerto>` (WSL lo reenvía solo).
Para editar: VSCode + extensión *WSL* (`code .` desde `~`).

Gotchas WSL: `autocrlf false` antes del clone (si ya clonaste con CRLF, borrar
y clonar de nuevo); master password seguro en `config/odoo.conf` (con el
default `admin`, el auto-guardado de Odoo 17 revienta con `DuplicateSectionError`
si el conf trae `[queue_job]`, y después todo da `Access Denied`); si el
8069/8072 está ocupado, crear con puertos libres.

---

## 16. Migración entre versiones Odoo (OCA)

Flujo autoguiado en dos etapas: primero el **código** de los módulos, después la **base de datos**.
Se usa desde el menú (opción 10) o directo:

```bash
omc migrar --proyecto ./mi-odoo --destino 19
omc migrar --proyecto ./mi-odoo --destino 19 --db mi_bd --sin-codigo
```

**Etapa 1 — módulos:** lee `repos.json` + `custom/`/`extras/` y para cada módulo verifica si ya
existe migrado a la versión destino (rama `X.0` en OCA/AdHoc/... vía `ls-remote`, sin clonar).
Clasifica: `✓` migrado upstream, `✗` sin migrar, `~` custom (código propio, sin upstream).
Para los sin migrar ofrece correr `odoo-module-migrator` (si falta, lo ofrece
instalar con pip en el momento; con `--yes` se instala solo)
sobre **copias** en `<proyecto>/migracion/<mod>/` — nunca muta el proyecto; revisa el diff antes de usar.

**Etapa 2 — BD:** clona `OCA/OpenUpgrade` en la rama destino (sparse: solo `openupgrade_framework`
+ `openupgrade_scripts`, se registra en `repos.json`), deja `openupgradelib` importable
(si falta, lo instala por pip; no reinstala si ya está), genera
`docker-compose.migrate.yml` (override con la **imagen Odoo destino** — sin esto la migración
correría con los binarios origen y no migraría nada) y `scripts/migrate_db.sh` (backup previo +
`docker compose -f docker-compose.yml -f docker-compose.migrate.yml run --rm odoo --
--database BD --update all --stop-after-init --load=base,web,openupgrade_framework`).

**Limitaciones:**
- OpenUpgrade exige pasar por cada versión intermedia: 17→19 se hace en dos corridas (17→18, 18→19);
  el asistente lo detecta y propone el primer salto.
- Odoo 20: deploy directo con `omc crear --version 20` (imagen oficial + `postgres:16`).
  La migración de BD hacia 20 depende de `OCA/OpenUpgrade@20.0`: si la rama no existe,
  OMC avisa (`sin rama 20.0` / `No se pudo clonar OpenUpgrade`) y aborta limpio sin generar nada.
- Siempre hay backup antes de migrar la BD (`scripts/backup.sh`).
- Los módulos custom requieren migración manual del código (el migrador ayuda, no hace magia).

---

## 17. VPS (producción)

**Instalación express en un VPS nuevo:**

```bash
pipx install odoo-manager-compose
# o (pip ≥23.1; con pip 22 de Ubuntu 22.04 / Python 3.10: sin --break)
pip install odoo-manager-compose --break-system-packages
omc --version  # abre el menú 1-13
```

Para VPS con monitor systemd, luego: `omc` se encarga de `/opt/omc` y `/opt` (sudo único, uso diario sin sudo).

Raíces custom: `OMC_HOME=... OMC_PROJECTS=... pipx install odoo-manager-compose`.

Prerrequisitos (una sola vez): Python ≥3.10, `python3-venv`, `git`, Docker + plugin compose y systemd de usuario. La primera ejecución de `omc` deja escribibles `/opt/omc` (datos) y `/opt` (proyectos) con sudo **una sola vez** (uso diario sin sudo).

Raíz de proyectos (`list`/`doctor`/`elegir`/monitor la escanean):
`$OMC_PROJECTS` → `$OMC_HOME` (compat) → `~/odoo-manager-compose` existente →
`~/odoo-create` existente (nombre anterior, solo migración) → `/opt`. Datos: `$OMC_HOME` → legados → `/opt/omc`.
`crear` genera en `<proyectos>/<nombre>` (pregunta `Carpeta del proyecto` en el
menú; `--salida` manda; sin permiso sale con la instrucción de sudo único).

Actualizar: `pipx upgrade odoo-manager-compose` o `pip install --upgrade odoo-manager-compose --break-system-packages` (pip 22: sin `--break`).

Variables: `OMC_HOME`, `OMC_PROJECTS`, `MONITOR_PORT` (8765), `MONITOR_HOST` (127.0.0.1), `ODOO_WEB_TOKEN`.

Monitor systemd (si lo querés persistente):

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/omc-monitor.service <<'EOF'
[Unit]
Description=Odoo Manager Compose - Monitor web (solo lectura)
After=network.target
[Service]
Type=simple
Environment=OMC_HOME=/opt/omc
Environment=OMC_PROJECTS=/opt
Environment=ODOO_WEB_TOKEN=$(python3 -c 'import secrets;print(secrets.token_urlsafe(32))')
ExecStart=%h/.local/bin/omc-monitor --host 127.0.0.1 --port 8765
Restart=on-failure
[Install]
WantedBy=default.target
EOF
chmod 600 ~/.config/systemd/user/omc-monitor.service
systemctl --user daemon-reload && systemctl --user enable --now omc-monitor
```

```bash
sudo loginctl enable-linger $USER   # arrancar el monitor sin login
systemctl --user status omc-monitor # logs/estado
```

Prerrequisitos del host: solo Docker (para los proyectos Odoo que `omc` genera/despliega).
`omc` mismo corre nativo: se abre el menú y se elige (crear, sync, monitor, etc.);
`omc list` / `omc doctor` quedan como diagnóstico directo.
