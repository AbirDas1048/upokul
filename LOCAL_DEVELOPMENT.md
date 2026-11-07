# Local Development

How to run **Upokul Travels & Holidays** on your own PC. Pick **one** way: [Docker](#1-docker) (any PC, nothing to install except Docker) or [Laragon](#2-laragon-windows) (Windows, if you already use Laragon).
What the project is and how it is built: [README.md](README.md).

**Contents:** [1. Docker](#1-docker) · [2. Laragon](#2-laragon-windows) · [3. Environment variables](#3-environment-variables) · [4. Troubleshooting](#4-troubleshooting)

## 1. Docker

No PHP or Node is needed on your PC; `vendor/` and `node_modules/` are installed inside the containers.

```bash
git clone <repo-url> upokul && cd upokul

# 1. Create the Docker env file
cp .env.docker.example .env.docker        # Windows cmd: copy .env.docker.example .env.docker

# 2. Edit .env.docker: fill OWNER_*, OFFICE_*, MAIL_*  (APP_KEY may stay empty in dev)
```

### Development stack (live reload, Vite hot reload)

```bash
docker compose -f docker-compose.dev.yml up -d --build
docker compose -f docker-compose.dev.yml logs -f app      # watch first start (composer install takes 1-2 min)
```

- If `APP_KEY` is empty the container generates one and saves it into `.env.docker`.
- Migrations run on every start.
- Run the queue and scheduler in separate terminals (mails are queued; without a worker they never send):

```bash
docker compose -f docker-compose.dev.yml exec app php artisan queue:work
docker compose -f docker-compose.dev.yml exec app php artisan schedule:work
```

- Tests and extra packages (dev stack only):

```bash
docker compose -f docker-compose.dev.yml exec app php artisan test
docker compose -f docker-compose.dev.yml exec app composer require <pkg>
```

### Production-like stack (assets built into the image, `--no-dev`)

`APP_KEY` is **required** in `.env.docker` (the container refuses to start without it).

```bash
docker compose up -d --build   # also starts the `queue` worker and `scheduler` containers
```

The `queue` and `scheduler` services restart automatically, so contact e-mails keep sending after a
reboot. Check them with `docker compose logs -f queue`.

### URLs and housekeeping

| Service | URL |
|---|---|
| App | http://localhost:8080 |
| phpMyAdmin | http://localhost:8081 (root / secret) |
| Vite (dev only) | http://localhost:5173 |
| MySQL from host | `127.0.0.1:3307` |

- Run **either** the dev or the prod stack, not both (both use port 8080).
- After editing `.env.docker`:
  - dev: `docker compose -f docker-compose.dev.yml up -d --force-recreate app`
  - production-like: `docker compose up -d --force-recreate app queue scheduler` (the worker and scheduler keep the old environment until they are recreated too).
- Stop: `docker compose [-f docker-compose.dev.yml] down` (add `-v` only if you want to wipe the database).
- Failed mail jobs: `docker compose exec app php artisan queue:failed` and `queue:retry all`.

## 2. Laragon (Windows)

```bash
# Put the project in D:\laragon\www\upokul (or any folder) and open Laragon's terminal
git clone <repo-url> upokul && cd upokul
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
```

Choose a database in `.env`:

- **SQLite (simplest):** keep `DB_CONNECTION=sqlite` and create the file: `type nul > database\database.sqlite`
- **MySQL (Laragon):** create database `upokul_travels` in HeidiSQL, then set `DB_CONNECTION=mysql`, `DB_HOST=127.0.0.1`, `DB_PORT=3306`, `DB_DATABASE=upokul_travels`, `DB_USERNAME=root`, `DB_PASSWORD=`

Set `MAIL_MAILER=log` (mail is written to `storage/logs/laravel.log`) or use Mailtrap, and fill `OWNER_*` / `OFFICE_*`. Then:

```bash
php artisan migrate --force
php artisan queue:work          # separate terminal, needed for contact e-mails
php artisan schedule:work       # optional separate terminal, retries failed mails
```

Open `http://upokul.test` (Laragon auto virtual host: Menu → Apache → Reload) or run `composer dev` and use `http://localhost:8000` (this starts the server, queue listener, log viewer and Vite together).

Laragon MySQL (3306) and the Docker MySQL (3307) can run side by side. Laragon's Apache may collide with Docker on port 8080/80; stop one of them.

Tests and formatting:

```bash
composer test          # in-memory SQLite, never touches your data
vendor/bin/pint        # format PHP
```

## 3. Environment variables

Two env files exist; both are git-ignored and created from a committed template:

| File | Used by | Template |
|---|---|---|
| `.env` | Laragon, VPS, Hostinger, AWS (non-Docker) | `.env.example` |
| `.env.docker` | Docker (dev and prod-like) | `.env.docker.example` |

Values you must fill in: `APP_KEY`, `APP_URL`, `DB_*`, `MAIL_*`, `OWNER_*`, `OFFICE_*`, `FACEBOOK_*`, `WHATSAPP_NUMBER`. Optional: `TRUSTED_PROXIES`, `CONTACT_LIMIT_*`, `TURNSTILE_*` (see comments in the templates).

Generate an app key without Laravel installed:

```bash
docker run --rm php:8.2-cli php -r "echo 'base64:'.base64_encode(random_bytes(32)).PHP_EOL;"
# or, with PHP installed:  php artisan key:generate --show
```

**Never commit `.env` or `.env.docker`.** Use a different `APP_KEY` and different passwords in production from the ones you use locally.

## 4. Troubleshooting

| Problem | Fix |
|---|---|
| `upokul_app_dev` keeps restarting / exits | `docker compose -f docker-compose.dev.yml logs app`. Usual causes: `.env.docker` missing (step 1 skipped), a port already in use, or the first `composer install` was interrupted (run `down`, then `up -d --build`) |
| `vendor/autoload.php` not found | Run `composer install` (Laragon/server) or restart the dev container |
| "No application encryption key has been specified" | `APP_KEY` empty in `.env` / `.env.docker`; then `php artisan config:clear` |
| Port 8080 / 8081 / 3307 / 5173 in use | Change the left side of the port mapping in the compose file |
| Contact form says success but no e-mail | The queue worker/cron is not running (`php artisan queue:work`), or SMTP credentials are wrong: check `failed_jobs`, the `contact_mails.status` column and the log |
| Laragon MySQL conflict with Docker | Docker MySQL is on 3307 on purpose, so both can run together |
