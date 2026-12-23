# Diseño — Servidor MCP para crear y editar contenido

## Contexto técnico

- Laravel 11.55, PHP 8.4. No hay Sanctum ni ningún mecanismo de token para API;
  `routes/api.php` solo expone el chat (`/api/chat`, `/api/chat/feedback`).
- `App\Http\Middleware\PrometheusBasicAuth` es el patrón existente de
  autenticación por credencial de configuración con `hash_equals`.
- `App\Models\Post` y `App\Models\Challenge` usan `HasSlug` (solo genera el slug
  si viene vacío) y `Taggable` (relación polimórfica con `App\Models\Tag`, que
  tiene `slug`). Sus hooks `saving` prerenderizan el Markdown y calculan
  `reading_minutes`.
- `AppServiceProvider::boot()` centraliza los efectos de guardar contenido:
  `PageCacheService::bump()`, log `content.saved` vía `LogService`,
  `IndexContentJob` para el RAG y `ChatAnswerCache::bumpRevision()` en posts.
- Enums disponibles: `EnglishLevel`, `PostStatus`, `ChallengeTopic`,
  `ChallengeDifficulty`. `Category` tiene `slug`.
- Rutas públicas: `posts.show` (`/journal/{slug}`) y `challenges.show`
  (`/challenges/{slug}`). Solo es público lo publicado con fecha pasada.
- En el panel, el slug del post se regenera al cambiar el título y los tags se
  eligen por id; son las fricciones que motivan la spec.

## Decisiones

- **D1.** El servidor MCP se implementa con el paquete oficial `laravel/mcp`,
  como servidor **web** (transporte HTTP) registrado en `routes/ai.php` en la
  ruta `/mcp`. Antes de nada se verifica que la versión instalable es compatible
  con Laravel 11.55 y PHP 8.4; si no lo fuera, se para y se tramita una enmienda.
  Motivo: elección del usuario; un único servidor remoto sirve hoy a Claude Code
  (transporte HTTP con cabecera) y a Claude Desktop (puente `mcp-remote` con
  cabecera), y queda preparado para añadir OAuth y usarlo como conector de
  claude.ai en una spec posterior.
- **D2.** La ruta `/mcp` **no** pertenece al grupo `web`: sin sesión, sin CSRF,
  sin `TrackVisit` ni `CachePublicPages`. Lleva el middleware de token (D3) y
  `throttle:60,1`. Motivo: es una API autenticada por token, no una página; R13.
- **D3.** Token único en configuración: `services.content_api.token`
  (`CONTENT_API_TOKEN`). Un middleware nuevo, `ContentApiToken`, exige
  `Authorization: Bearer <token>` y compara con `hash_equals`. Si el token
  configurado está vacío, responde `401` **en cualquier entorno**, también en
  local. Motivo: R1 y R2; a diferencia de Prometheus, este endpoint escribe
  contenido público, así que falla cerrado siempre.
- **D4.** La lógica vive en dos servicios de `app/Services/Content`:
  `ContentPublisher` (crear y actualizar posts y challenges) y `ContentCatalog`
  (listados y lecturas). Las herramientas MCP son adaptadores finos que validan
  la forma, llaman al servicio y serializan el resultado. Motivo: testeable sin el
  transporte MCP y reutilizable por un futuro REST o comando.
- **D5.** Herramientas: `list_catalog`, `list_posts`, `get_post`, `create_post`,
  `update_post`, `list_challenges`, `get_challenge`, `create_challenge`,
  `update_challenge`. Las de lectura se anotan como de solo lectura. Ninguna
  borra. Motivo: R3–R8 y R11.
- **D6.** Validación con el `Validator` de Laravel dentro de `ContentPublisher`,
  con reglas equivalentes a los formularios de Filament (`Rule::enum` para los
  enums, `exists:categories,slug`, `unique` de slug por tabla). Un fallo devuelve
  un resultado de error de la herramienta con los mensajes por campo. La
  creación/actualización y la sincronización de tags van en una transacción.
  Motivo: R9, sin efectos parciales.
- **D7.** Slug: si viene, se guarda tal cual (`HasSlug` no lo toca porque no está
  vacío); si no, lo genera `HasSlug` desde el título. En la actualización el slug
  identifica el contenido y **no** se puede cambiar. Motivo: R4, R7; cambiar slugs
  rompe enlaces y el índice del chat.
- **D8.** Categoría por slug. Tags por nombre: se buscan por
  `Str::slug($nombre)` y se crean si no existen. En la actualización, si se envía
  la lista de tags, **sustituye** a la actual (`sync`); si no se envía, no se
  toca. Motivo: R5, R7.
- **D9.** `published_at` acepta ISO 8601; sin zona horaria se interpreta en la
  zona de la aplicación. Si el estado es publicado y no se envía fecha, se usa
  `now()`. Una fecha futura con estado publicado queda programada, como en el
  panel. Motivo: coherencia con el comportamiento existente.
- **D10.** Se guarda siempre mediante Eloquent (`create`/`update` sobre el
  modelo), sin consultas directas, para que se disparen los hooks y los eventos
  de `AppServiceProvider`. No se duplica ningún efecto. Motivo: R10.
- **D11.** Cada escritura registra `LogService::info('content.mcp.write', [type,
  slug, operation])`, además del `content.saved` existente. Nunca se registra el
  token ni el cuerpo. Motivo: R12; distinguir lo escrito por el agente de lo
  escrito en el panel.
- **D12.** La respuesta de crear/actualizar/leer es JSON en texto con `slug`,
  `url` (absoluta, con `route('posts.show')` / `route('challenges.show')`),
  `status`, `published_at`, `reading_minutes` (posts) y, en las lecturas, todos
  los campos editables con tags por nombre y categoría por slug. Motivo: R3, R6,
  R8; el agente puede leer, corregir y reenviar sin traducir ids.
- **D13.** La configuración de clientes se documenta en `README.md`: Claude Code
  con `claude mcp add --transport http devjourney <APP_URL>/mcp --header
  "Authorization: Bearer …"` y Claude Desktop con `npx mcp-remote <url> --header
  …`. `CONTENT_API_TOKEN` se añade a `.env.example` y a `docs/infrastructure.md`.
  Motivo: regla de `AGENTS.md` sobre cambios de infraestructura.

## Cambios de datos

- Sin cambios de esquema.
- Dependencia nueva: `laravel/mcp`.
- Fichero de rutas nuevo `routes/ai.php`.
- Nueva clave de configuración `services.content_api.token`
  (`CONTENT_API_TOKEN`), documentada en `.env.example` y
  `docs/infrastructure.md`.

## Seguridad

- El token da permiso de escritura sobre contenido público: debe ser aleatorio y
  largo (p. ej. `openssl rand -hex 32`), vive solo en el `.env` del servidor y en
  la configuración local del cliente MCP. Rotarlo es cambiar el `.env`.
- Falla cerrado sin token configurado (D3) y compara en tiempo constante.
- Sin borrado ni cambio de slug (R11, D7): un token filtrado puede crear o
  modificar contenido, pero no hacerlo desaparecer; el log `content.mcp.write`
  permite localizar y revertir lo escrito.
- `throttle:60,1` limita abusos y bucles de un agente (R13).
- La ruta queda fuera del grupo `web`, así que no hay cookies ni CSRF implicados.
- El contenido se renderiza con el `MarkdownRenderer` existente, igual que el que
  se escribe en el panel.
- Un agente puede publicar directamente: es una decisión del usuario. El rastro
  de D11 y la edición por slug permiten corregir.

## Preguntas abiertas

(ninguna)
