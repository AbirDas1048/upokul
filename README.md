# Upokul Travels & Holidays

A single-site marketing and enquiry web application for **Upokul Travels & Holidays**, a travel agency based in Chattogram, Bangladesh.

> **Running it locally?** See **[LOCAL_DEVELOPMENT.md](LOCAL_DEVELOPMENT.md)** (Docker or Laragon). Production deployment instructions are kept in a private `PROD_DEPLOYMENT.md` that is not committed to Git.

## 1. Project overview

Visitors browse a landing page (hero, journeys/destinations, services, process, gallery, reviews, FAQ, CTA, WhatsApp button) and send an enquiry through the contact form. The enquiry is stored in the database and e-mailed to the office; the visitor gets an automatic thank-you e-mail.

| Route | Purpose |
|---|---|
| `GET /` | Main landing page |
| `GET /demo1`, `/demo2`, `/demo3` | Alternative design themes of the landing page |
| `POST /contact` | Contact-form submit (AJAX only, rate-limited) |
| `GET /up` | Health check |

There is no login or admin panel; the contact form is the only feature that writes data.

## 2. Technical overview

| Area | Technology |
|---|---|
| Language | PHP `^8.2` (8.3 recommended), JavaScript (ES modules), Blade, CSS |
| Backend framework | Laravel 12 |
| Frontend | Blade templates, Bootstrap 5, Tailwind CSS 4, Swiper, SweetAlert2, Font Awesome |
| Build tool | Vite 7 (`laravel-vite-plugin`), Node `^20.19` or `>=22.12` |
| Database | MySQL 8 in Docker/production; SQLite for the simplest local setup and for tests (in-memory) |
| Cache | Laravel cache, `file` (Docker) or `database` (default `.env.example`). Used for rate limiting and the duplicate-submit lock (`Cache::add`) |
| Sessions | `file` (Docker) or `database` |
| Queue | **Yes**: `database` driver. Contact e-mails run in `SendContactMailJob` (3 tries, 10 s backoff, 60 s timeout). Needs a `queue:work` process |
| Scheduler | **Yes**: `contact:resend-failed` every 5 minutes (re-queues failed / stuck e-mails). Needs `schedule:run` (cron) or `schedule:work` |
| Mail | SMTP (Mailtrap for dev; any SMTP/SES in production); `log` mailer for local |
| Web server | Apache (Docker image), Nginx/Apache elsewhere |
| Containers | Docker + Compose (dev and prod-like stacks), phpMyAdmin for DB GUI |
| Tests / quality | PHPUnit 11, Laravel Pint, GitHub Actions CI, Semgrep, SonarQube |

## 3. Design patterns

| Pattern | Where |
|---|---|
| **MVC** | `HomeController` + Blade views + `ContactMail` Eloquent model |
| **Service layer** | `ContactService` (validate, sanitise, save, dispatch) and `ContactSpamGuard` (honeypot, signed form token, duplicate lock, Turnstile) keep the controller thin |
| **Queue / Job (async command)** | `SendContactMailJob` sends mail off the request cycle with retries |
| **State machine** | `ContactMail.status`: Pending → Processing → Sent / Failed, moved by a single atomic conditional `UPDATE` so concurrent workers never double-send |
| **Middleware (chain of responsibility)** | `SecurityHeaders` (CSP with per-request nonce, HSTS, etc.), `throttle:contact` |
| **Rate limiter** | Named limiter `contact` in `AppServiceProvider` (per IP, per e-mail, site-wide) |
| **Mailable** | `ContactMailMailable`, `ContactThankYouMailable` |
| **Layout + partials (composite view)** | `layouts/landing.blade.php` + `partials/sections/*` + `partials/heroes/*` (three hero themes) |
| **Configuration object** | `config/custom.php` and `config/destinations.php` read from `.env`; no hard-coded business data in views |
| **Command + scheduler** | `contact:resend-failed` Artisan command run by the Laravel scheduler |

## 4. Architecture

```
Browser
  │  GET /, /demo1..3                       POST /contact (AJAX)
  ▼                                           ▼
Web server (Apache / Nginx) → public/index.php → Laravel
  │                            Middleware: SecurityHeaders, CSRF, throttle:contact
  ▼                                           ▼
HomeController ───────────────→ ContactService
  │ renders Blade                 ├─ ContactSpamGuard (honeypot, token, duplicate, Turnstile)
  │ (layout + partials)           ├─ validation + sanitising
  ▼                               ├─ ContactMail (DB, transaction)
HTML + Vite assets                └─ dispatch SendContactMailJob (after commit)
                                                  │
                          queue (database) ◄──────┘
                                  │  queue:work
                                  ▼
                       SendContactMailJob → SMTP → office + visitor
                                  ▲
        Scheduler (every 5 min): contact:resend-failed re-queues Failed / stuck rows
```

```
app/
  Http/Controllers/HomeController.php      pages + contact endpoint
  Http/Middleware/SecurityHeaders.php      CSP and browser hardening
  Services/ContactService.php              contact business logic
  Services/ContactSpamGuard.php            anti-spam checks
  Jobs/SendContactMailJob.php              queued e-mail with atomic claim
  Mail/                                    Mailables (office + thank-you)
  Models/ContactMail.php                   contact_mails table
  Console/Commands/ResendFailedContactMails.php
config/custom.php, config/destinations.php business data from .env / destination catalogue
resources/views, resources/css, resources/js   Blade + Vite sources
routes/web.php, routes/console.php         routes and scheduler
docker/, Dockerfile, Dockerfile.dev, docker-compose*.yml
tests/Feature, tests/Unit
```

### Security

The contact form is the only public endpoint that writes data, so it is layered:

| Threat | Protection |
|---|---|
| Floods / repeated submits | Rate limiter `contact`: per IP (3/min, 10/h), per e-mail (3/h), site-wide (200/h) → HTTP 429. Tunable with `CONTACT_LIMIT_*` |
| Bots filling every field | Invisible honeypot (fake "success", nothing stored) |
| Scripts posting without loading the page | Encrypted form token: unforgeable, expires after 6 h, must be ≥ 3 s old |
| Double-click / replay | Same message from the same address accepted once per 10 min |
| Real bots (optional) | Cloudflare Turnstile via `TURNSTILE_SITE_KEY` / `TURNSTILE_SECRET_KEY` (fails closed) |
| Mail-bombing through the thank-you mail | Per-address limit and link limits |
| SQL injection / header injection / XSS / CSRF | Eloquent only; CR/LF stripped; Blade escaping + nonce-based CSP; CSRF token on `POST /contact` |
| Browser hardening | CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, HSTS (HTTPS only) |

Run `composer audit` and `npm audit` regularly.

### Assets

All assets are served by the app itself (no hot-linked third-party images), which keeps the CSP strict.

| Type | Location |
|---|---|
| Logo, banner, favicon | `public/images/` |
| Destination photos | `public/images/destinations/{slug}-800.jpg` and `{slug}-1400.jpg`, metadata in `config/destinations.php` |
| Video, PDFs, fonts | `public/videos/`, `public/docs/`, `public/fonts/` |
| Future uploads | `storage/app/public/` via the `public` disk (`php artisan storage:link`); store only the relative path in the DB |

Rules: committed static assets live under `public/`; uploaded or large files go to a storage disk (if the disk returns cross-origin URLs add the origin to `img-src`/`media-src` in `SecurityHeaders.php`); never store image bytes in the database; use lowercase kebab-case names and optimised files; keep `width`/`height`, `alt` and `loading="lazy"` on images.

### Testing

Tests always run against in-memory SQLite with the array mailer, array cache and sync queue (pinned in `tests/bootstrap.php`), so they never touch real data or send mail.

```bash
composer test          # php artisan test
vendor/bin/pint        # format PHP
```
