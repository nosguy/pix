# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Pixelfed — federated (ActivityPub) photo-sharing platform built on Laravel 12 / PHP 8.3+. Frontend is Vue 2 + Bootstrap 4 compiled with Laravel Mix (webpack). Server uses Redis (cache, sessions optional, queues), Horizon for queue management, MySQL/MariaDB for storage, and S3-compatible object storage for media.

## Branching & contribution rules

- PRs target `staging`, not `dev`. `dev` is the deployable branch; `master` is reserved for v1.0.
- **Never commit compiled assets** (anything Laravel Mix produces under `public/css` and `public/js`). Maintainers regenerate and commit those — committing them yourself will be rejected on review as a security/auditability concern.

## Common commands

Backend / PHP:
- `composer install` — install PHP deps
- `php artisan test` — run the full Pest/PHPUnit suite (uses `.env.testing`, sqlite)
- `php artisan test --filter=ClassName` or `vendor/bin/pest --filter='pattern'` — run a subset
- `vendor/bin/pint` — format PHP (Laravel Pint, the project's only PHP linter)
- `php artisan horizon` — run the queue worker (Redis-backed); jobs will not process without it
- `php artisan tinker` — REPL

First-time install / instance setup (run once):
- `php artisan instance:actor` — generate the instance's ActivityPub keypair (required for federation)
- `php artisan passport:keys` — generate OAuth signing keys
- `php artisan import:cities` — seed the `places` data
- `php artisan user:create` — create an admin user

Frontend:
- `npm install`
- `npm run development` (alias `npm run dev` via `mix`) / `npm run production` — build
- `npm run watch` — rebuild on change

Local dev environments:
- DDEV: `ddev start` (config in `.ddev/config.yaml`, PHP 8.4, MariaDB 11.8, domain `pixelfed.ddev.site`)
- Docker compose: there are two compose files — `compose.yml` (newer, serversideup/php-based, see `DOCKER_COMPOSE_SETUP.md`) and `docker-compose.yml` (legacy). Prefer `compose.yml` for new work.

CI runs `php artisan test` against PHP 8.3 with sqlite — see `.github/workflows/laravel.yml`. Mirror that locally before pushing.

## Architecture

### Multi-domain routing
Routes are split by domain via `Route::domain(config('pixelfed.domain.app'))` and `…domain.admin`. The two domains can be the same host or distinct:
- `routes/web.php` — main app (auth, profile, timeline web UI)
- `routes/web-admin.php` — admin panel (mounted on `ADMIN_DOMAIN`)
- `routes/web-api.php` — internal/web XHR endpoints used by the SPA
- `routes/api.php` — public API (Mastodon-compatible v1/v2 + Pixelfed extensions) **and** the federation endpoints (`/f/inbox`, `/users/{username}/inbox`, `.well-known/webfinger`, nodeinfo, host-meta)
- `routes/web-portfolio.php` — portfolio subsystem
- Federation/ActivityPub HTTP endpoints live alongside the public API in `routes/api.php`, not in a separate file

### Service layer (`app/Services/`)
Pixelfed is service-oriented to a degree unusual for a Laravel app: most read paths go through `*Service` static classes (`StatusService`, `AccountService`, `ProfileService`, `HomeTimelineService`, `NotificationService`, `MediaService`, `HashtagService`, `RelationshipService`, …). These services aggressively cache to Redis. **When you mutate a model, find and call the matching service's `del`/`refresh`/`forget` method or your change will not appear in feeds/profiles** — controllers and jobs already do this; new code must too.

`ConfigCacheService` (and the `config_cache('key')` helper in `app/helpers.php`) is the runtime config layer used in place of `config()` for admin-tunable values. Don't replace `config_cache()` calls with `config()` blindly — the cache is what makes admin settings effective without restart.

### Job pipelines (`app/Jobs/*Pipeline/`)
Almost all write/federation work is async via per-domain "pipeline" namespaces — `StatusPipeline`, `InboxPipeline`, `FollowPipeline`, `LikePipeline`, `MediaPipeline`, `DeletePipeline`, `NotificationPipeline`, etc. ActivityPub deliveries fan out through `ActivityPubDeliveryService`. Long pipelines mean: **don't expect side-effects in the same request**, and Horizon must be running to observe results in dev.

### ActivityPub
- `app/Util/ActivityPub/Inbox.php` — single dispatch point for inbound activities (Create/Follow/Like/Announce/Undo/Delete/Move/…)
- `app/Util/ActivityPub/Helpers.php` — actor + object fetching/validation, used everywhere that takes a remote URL
- `app/Util/ActivityPub/HttpSignature.php` — request signing/verification
- `app/Util/ActivityPub/Validator/` — per-activity payload validators
- `app/Services/Federation/ActiveSharedInboxService.php` — shared-inbox cache for delivery fan-in

### Frontend
- Source: `resources/assets/js` (Vue 2 SFCs and entry points) and `resources/assets/sass`
- Multiple entry bundles wired up in `webpack.mix.js` — there is no single SPA. `spa.js` is the main app shell; `compose.js`, `admin.js`, `portfolio.js`, `groups.js`, etc. are independent bundles loaded by their respective Blade pages.
- Aliases: `@` → `resources/assets/components`, `~` → `resources/assets/js/components`
- Blade views live in `resources/views/` (organized by feature, e.g. `status/`, `profile/`, `admin/`, `federation/`)

### Tests
Pest 4 on top of PHPUnit. Existing tests use `tests/Feature` and `tests/Unit` and biased toward ActivityPub utilities (`tests/Unit/ActivityPub/`, `WebfingerTest`, `BearcapTest`, `APAnnounceStrategyTest`, `PurifierTest`). `tests/database.sqlite` is the default test DB. Coverage is light — when adding features that touch federation or parsing, lean toward adding a unit test in the same style.

## Conventions worth knowing

- **Snowflake IDs**: `pixelfed/laravel-snowflake` is in use; many models use the `HasSnowflakePrimary` trait. IDs are 64-bit integers, not UUIDs, and not auto-increment — don't assume sequential ordering.
- **HTML sanitization** goes through `stevebauman/purify` (config in `config/purify.php`) plus `SanitizeService`. Don't introduce raw HTML into status/bio/etc. fields without routing through these.
- **Image processing** is via `intervention/image` with a vips driver preferred (`intervention/image-driver-vips`). FFmpeg via `pbmedia/laravel-ffmpeg` for video.
- The SPA expects a Mastodon-compatible response shape from `Api/V1/*` controllers — when modifying a v1 endpoint, check Mastodon's docs for field names rather than inventing new ones; mobile clients depend on this compatibility.
- `app/helpers.php` is autoloaded globally (`composer.json`'s `autoload.files`). New global helpers go there, but prefer services.

---

## Local deployment status — Owl Cottage Photos (paused 2026-05-06)

Self-hosted instance at `https://photos.owlcottage.org`. Stack: docker compose (`compose.yml`), serversideup/php image, MariaDB/MySQL 8.0, Redis, Horizon, Caddy on the host terminating TLS and reverse-proxying to `localhost:8080`. Persistent data lives under `/srv/apps/pixelfed/{mysql-data,redis-data,storage,bootstrap-cache}` (canonical convention — never inside the repo). Container UID is 33 (www-data); host paths must be chowned 33:33.

### What's done
- Compose containers healthy (app/db/redis/horizon/scheduler).
- HEIC uploads work end-to-end after patching client-side MIME validation in 5 Vue components (`ComposeModal.vue`, `ComposeClassic.vue`, `DirectMessage.vue` x2, `StoryCompose.vue`) — browsers report `file.type=""` for HEIC on Linux, so an extension-based fallback was added before the `$.inArray` check. Server-side ImageOptimize → ImageResize → ImageThumbnail chain produces the JPG and thumbnail.
- **HEIC server-side conversion (fixed 2026-05-07)**: jobs were silently being run inline in FPM and crashing with `libvips does not seem to be installed correctly`. Two compounding causes: (1) `config/queue.php` reads `env('QUEUE_DRIVER', 'sync')` — Pixelfed never modernized to `QUEUE_CONNECTION` — so `.env` had `QUEUE_CONNECTION=redis` but Laravel resolved `queue.default = 'sync'`. Every dispatch ran inline. (2) FPM has `ffi.enable=preload`, which forbids runtime FFI; the Intervention vips driver uses Jcupitt php-vips (FFI), so it crashes inside FPM. Horizon (CLI) is unaffected. Fix: added `QUEUE_DRIVER=redis` to `.env` next to the existing `QUEUE_CONNECTION=redis`. Always set `QUEUE_DRIVER` in this codebase, not just `QUEUE_CONNECTION`. After changing, `docker compose up -d --force-recreate pixelfed horizon`. Backfilled the 10 stuck `image/heic` rows by re-dispatching `ImageOptimize` for each.
- Upload size limit raised: `pixelfed.max_photo_size` is the *only* knob and applies to **both photos and videos** (`MAX_VIDEO_SIZE` is dead config, removed from `.env`). Now 1,000,000 KB (≈976 MB). PHP and nginx already at 2048M.
- Cloudflare was capping uploads (Free=100MB, Business=500MB) — now grey-clouded; Caddy on the host handles 443 with a real LE cert. Origin port 8080 should be closed to the internet at some point (still open as of this note).

### Where it stopped — OIDC login
- Provider: Authentik at `https://auth.owlcottage.org/`. Env wired via `PF_OIDC_*` in `.env`. Flow logic: `RemoteOidcController@start` and `@handleCallback` (routes in `routes/web.php`); provider class `App\Services\UserOidcService`. Callback URL: `https://photos.owlcottage.org/auth/oidc/callback`.
- Symptom: clicking "Login with Owl Cottage ID" (label changed from "Sign-in with OIDC" in `resources/views/auth/login.blade.php:119`) successfully bounces through Authentik and the callback returns **302 → /login** with the user still anonymous. `user_oidc_mappings` table is empty.
- **Leading hypothesis:** `RemoteOidcController::createUser()` validates `unique:users` on email/username. User id=2 (`Wise-Kaonashi`, `wise.kaonashi@gmail.com`, `register_source=web`, no media, no statuses) was registered locally during testing and likely collides with the OIDC profile email. ValidationException → silent redirect back. RemoteOidcController has no "merge with existing local user by email" path — it only creates new users.
- **Next steps to try in the morning:**
  1. Add `LOG_CHANNEL=stderr` to compose.yml's pixelfed service env and recreate, OR `chmod 0775 /srv/apps/pixelfed/storage/logs` so daily channel can write — currently nothing reaches `storage/logs/laravel.log` because of perms / log destination. Then retry OIDC and read the actual exception in `docker logs pixelfed-app`.
  2. If hypothesis confirmed: delete user 2 (`docker exec pixelfed-app php artisan tinker --execute='App\User::find(2)->delete();'`) and retry — should create a fresh user via OIDC and populate the mapping.
  3. Better long-term: patch `RemoteOidcController::handleCallback` to look up an existing user by email before falling through to `createUser()`, and create a `UserOidcMapping` row linking it. Worth upstreaming.

### Operational gotchas worth remembering
- `App\Util\Site\Config` caches the entire SPA bootstrap config (`window.App.config`) for 15 minutes under `api:site:configuration:_v0.9`. Direct `ConfigCacheService::put()` writes don't bust it — call `App\Util\Site\Config::refresh()` afterwards or admin-panel writes will silently lag.
- `serversideup/php` v4.3.x ignores `PUID`/`PGID`. Use chown 33:33 on bind mounts.
- The container has no `.env` file — env comes from compose.yml's `environment:` block. `docker compose restart` keeps the running env; only `up -d --force-recreate` picks up newly-edited values.
- MySQL 9 rejects Pulse's `create_pulse_tables` migration (disallowed `md5()` in generated column). Stay on `mysql:8.0`.
- The serversideup image's nginx config is at `/etc/nginx/site-opts.d/`, not `/etc/nginx/conf.d/` — `nginx -T` is the easiest way to inspect. Body-size and PHP limits come from the env vars `NGINX_CLIENT_MAX_BODY_SIZE`, `PHP_POST_MAX_SIZE`, `PHP_UPLOAD_MAX_FILE_SIZE`.
