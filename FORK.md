# Owl Cottage Photos — Pixelfed fork

This is the deployable fork of [pixelfed/pixelfed](https://github.com/pixelfed/pixelfed)
that powers `https://photos.owlcottage.org`. The `dev` branch tracks our deploy state;
upstream changes are merged in periodically. Patches that are upstream-worthy are also
sent to `pixelfed/pixelfed` against `staging`.

For the upstream project intro and feature list, see [README.md](README.md).
For day-to-day operational context (paths, gotchas, running services), see
[CLAUDE.md](CLAUDE.md).

## What this fork changes

Everything below is on top of upstream `dev`. None of the changes are dependent on the
others; they were stacked up over time as we hit each issue on a real deployment.

### Media

- **HEIC uploads work end-to-end.** Browsers report `file.type = ""` for HEIC on Linux,
  so the five compose components (`ComposeModal.vue`, `ComposeClassic.vue`, two
  `DirectMessage.vue`, `StoryCompose.vue`) now fall back to a filename-extension MIME
  lookup before validating against the allowlist. The same lookup also covers `.mov`
  and `.m4v`.
- **MOV uploads work end-to-end** via a new `App\Jobs\VideoPipeline\VideoTranscode`
  job. Uploads with mime `video/quicktime` or `video/x-m4v` get transcoded to H.264 +
  AAC mp4 with `+faststart`, then chained into the existing `VideoThumbnail` pipeline.
  Both `ComposeController` and `Api\ApiV2Controller` route the new mimes to it.
- **Bogus `video/mov` mime cleaned up.** Upstream's admin allowlist exposes
  `video/mov`, which is not a real IANA mime — `finfo` returns `video/quicktime` for
  actual `.mov` files, so the validator silently rejected every upload that the UI
  said was allowed. `AdminSettingsController`, the admin Vue UI, and `StoryFetch`'s
  mime-to-extension table have all been corrected to use `video/quicktime` (and add
  `video/x-m4v`). The Vue parser still accepts the legacy `video/mov` so existing
  cached config values keep working until they're rewritten.
- **Image pipeline errors stop being swallowed.** `ImageResize`, `ImageThumbnail`, and
  the `Image` resize/EXIF/Blurhash methods used to gate their `Log::error` calls on
  `config('app.dev_log')` and only catch `\Exception`. They now catch `\Throwable` and
  log unconditionally with the media id and exception class — which is the only reason
  we found the FPM/FFI vips bug (see CLAUDE.md).

### Auth — OIDC

- **Existing-user merge by email.** `RemoteOidcController::handleCallback` now looks
  up an existing local user by email before falling through to `createUser`. If found,
  it creates a `UserOidcMapping` row and signs the user in. This fixes the case where
  a user was registered locally first and then tries to sign in via the IdP — without
  this, the unique-email validator throws and the callback redirects back to `/login`
  with no error in the UI.
- **`createUser` validation failures now surface.** Caught explicitly and re-rendered
  to `/login` with the validator errors plus a `Log::error` line including the
  oidc_id, email, and field errors.
- **OIDC-only login mode.** New `PF_OIDC_ONLY` env var (config key
  `remote-auth.oidc.only_oidc`). When true, the login page hides the local
  email/password form, the Mastodon login section, and the registration link, leaving
  the OIDC button as the sole option. The `/login` POST route still exists — this is
  UI-only.
- **Login button label** is "Login with Owl Cottage ID" (was "Sign-in with OIDC").

### Deployment / infrastructure

- **`compose.yml`** (newer, `serversideup/php`-based) replaces the legacy
  `docker-compose.yml`. Uses `/srv/apps/pixelfed/{mysql-data,redis-data,storage,bootstrap-cache}`
  bind mounts (host UID 33), MySQL 8.0 (NOT 9 — Pulse migration breaks on it), Redis
  7-alpine, and Horizon as a separate service. Container env comes from `.env` directly;
  no `.env` lives inside the container. Body-size and PHP limits are set via env vars
  (`NGINX_CLIENT_MAX_BODY_SIZE`, `PHP_POST_MAX_SIZE`, `PHP_UPLOAD_MAX_FILE_SIZE`).
- **Repo storage scaffolding removed.** `storage/app/cities.json` (~770k lines), the
  default avatar/header/no-preview placeholders, and a tree of empty `.gitignore`
  files are no longer committed — the running container provisions everything it needs
  via `AUTORUN_LARAVEL_STORAGE_LINK` and `php artisan import:cities` on first install.
- **`CLAUDE.md`** captures the operational state: HEIC fix history, the `QUEUE_DRIVER`
  vs `QUEUE_CONNECTION` gotcha (Pixelfed reads `QUEUE_DRIVER`; setting only the modern
  `QUEUE_CONNECTION` silently leaves jobs on `sync`), the OIDC investigation log,
  Cloudflare upload-cap workaround, the `Util/Site/Config::refresh()` requirement
  after admin writes, and design notes for 1Password-managed secrets and complementary
  backups.

## Quickstart for a fresh deployment

1. Clone this fork, `cd` into it, copy `.env.example` to `.env`, fill in the secrets
   and `MEDIA_TYPES` (include `video/quicktime` if you want MOV support to work end-to-end).
2. Set `QUEUE_DRIVER=redis` **and** `QUEUE_CONNECTION=redis` in `.env`. See CLAUDE.md
   for the why — setting only the latter silently breaks async jobs.
3. Pre-create the host bind mounts owned by UID 33:
   ```sh
   sudo install -d -o 33 -g 33 \
     /srv/apps/pixelfed/{mysql-data,redis-data,storage,bootstrap-cache}
   ```
4. `docker compose up -d` (uses `compose.yml` automatically).
5. First-time setup runs in the container — `php artisan instance:actor`,
   `passport:keys`, `import:cities`, `user:create`. AUTORUN handles
   migrations / storage link / config + route + view caches.
6. Front everything with a TLS reverse proxy (Caddy in our case) on the host. Cloudflare
   in front of that will cap uploads at 100 MB on free tier — use grey-cloud for the
   subdomain or upgrade.

## Branching & contribution

- This branch is `dev` and tracks `owlcottage/dev`.
- Upstream PRs target `pixelfed/pixelfed:staging`, not `dev`. If you patch something
  here that should go upstream, cherry-pick onto a branch from `staging`, open the PR,
  then keep the local copy on `dev` until upstream merges and we pull it back.
- **Never commit compiled assets** under `public/css` or `public/js`. Maintainers
  regenerate these. (Some compiled-asset diffs already exist on this branch from
  earlier; do not extend that pattern.)
