# Menu — digital menus, orders and reservations for restaurants

منيو أونلاين وأوردرات وريزرفيشن لكل مطعم على رابط خاص وكود QR.

A multi-tenant SaaS where each restaurant gets its own public menu page, a QR code to print, and a dashboard to run it. Customers scan, browse, order, and book a table; the restaurant confirms the order with a code sent to the customer's phone.

## Features

- **Public menu per restaurant** at `/r/{restaurant}`, with themes and menu modes.
- **QR codes** generated per restaurant, ready to print.
- **Categories, items and options** with prices and option values.
- **Orders** confirmed by a code sent to the customer's phone, and **reservations** with rate limiting.
- **Per-restaurant modules** (offers, settings) so a plan can enable or hide features.
- **Roles**: super admin, restaurant admin and cashier, plus an activity log.

## Stack

| Layer | What it uses |
| --- | --- |
| Backend | Laravel 12, PHP 8.2+, MySQL |
| Frontend | Blade, Bootstrap 5, Vite, Arabic-first UI |
| Realtime | Laravel Reverb (websockets) with Pusher fallback |
| Extras | endroid/qr-code, sortablejs |

## CI/CD

Every push runs the test suite on PHP 8.2, 8.3 and 8.4 in GitHub Actions:

![Tests](https://github.com/AhmedZake33/menu/actions/workflows/tests.yml/badge.svg?branch=main)

Deployment is automated too: a push to `development` triggers a workflow that connects to the server over SSH and runs `composer install --no-dev`, `npm ci && npm run build`, `php artisan migrate --force`, then rebuilds the config, route and view caches. No manual deploy step.

## Run it locally

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
php artisan serve
```

## Live

https://menu.tafratech.com
