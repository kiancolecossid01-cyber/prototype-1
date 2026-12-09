# EcoTrace Garbage Collection Monitoring Prototype

EcoTrace is a Laravel-based garbage collection monitoring prototype for Digos City. It includes role-based dashboards for CENRO administrators, garbage truck drivers, and residents.

## Implemented Prototype Features

- Secure login and resident registration
- Admin, driver, and resident role separation
- Garbage truck, route, collection point, driver, and resident management
- Ordered route points and route assignments
- QR identifier generation and collection verification
- Collected weight, waste type, and collection status recording
- Duplicate-safe offline collection queue using IndexedDB
- Service worker shell caching and automatic synchronization
- GPS location submissions and admin fleet monitoring
- Incident and full-truck reporting
- Resident pickup requests, missed collection reports, and notifications
- Demonstration feedback sentiment classification
- OSRM road-network route suggestions
- Demonstration delay predictions clearly labeled as sample data
- Daily, weekly, monthly, yearly, custom, filtered, and CSV reports

## Technology Stack

- Laravel 13 and PHP 8.4
- Blade and Tailwind CSS
- Vanilla JavaScript
- MySQL for local development
- SQLite in-memory database for automated tests
- OSRM public routing service
- IndexedDB and service workers
- PHPUnit feature tests

This prototype uses Blade rather than a separate React/TypeScript application. It is suitable for a capstone prototype, but not for production operation without completing the remaining deployment, external integration, and data-validation work listed below.

## Local Setup

Requirements:

- PHP 8.4
- Composer
- Node.js and npm
- MySQL 8.x with PHP PDO MySQL support

Before migrating, create the `ecotrace` database and set `DB_PASSWORD` in `.env` as described in [MySQL Configuration](#mysql-configuration).

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run build
php artisan serve --host=127.0.0.1 --port=8000
```

Open `http://127.0.0.1:8000`.

## Prototype Accounts

| Role | Email | Password |
|---|---|---|
| CENRO administrator | `admin@ecotrace.local` | `Password123!` |
| Driver | `driver@ecotrace.local` | `Password123!` |
| Resident | `resident@ecotrace.local` | `Password123!` |

Change these passwords before deployment.

## Main Routes

| Feature | URL |
|---|---|
| Login | `/login` |
| Resident registration | `/register` |
| Admin dashboard | `/admin/dashboard` |
| Trucks | `/admin/trucks` |
| Collection points | `/admin/points` |
| Routes | `/admin/routes` |
| Route assignments | `/admin/assignments` |
| QR identifiers | `/admin/qr-codes` |
| GPS monitoring | `/admin/monitoring` |
| Resident requests | `/admin/resident-requests` |
| Route intelligence | `/admin/intelligence` |
| Collection reports | `/admin/reports` |
| Driver collections | `/driver/collections` |
| Driver incidents | `/driver/incidents` |
| Resident portal | `/resident/dashboard` |

## Offline Collections

1. Open the driver collection page while connected.
2. Disconnect the device or enable browser offline mode.
3. Select an active assignment and use its cached QR identifier.
4. Enter weight and waste type.
5. The record is stored in IndexedDB.
6. When connectivity returns, it is sent to `/driver/collections/sync`.

The server rejects unauthorized assignments and invalid QR/route combinations. Repeated client UUIDs or assignment-point pairs are returned as duplicates.

## Intelligent Features

### Route suggestions

The route service submits coordinates to the OSRM public road-routing API. It requests road duration and distance matrices, applies an A* search order, and requests the final GeoJSON geometry. This is not a straight-line estimate.

Network failures, invalid responses, and unavailable routing data are handled explicitly. A production deployment should use a controlled routing provider or self-hosted OSRM instance.

### Feedback classification

The feedback classifier is a demonstration implementation with a small fixed vocabulary. It is not trained or validated using real resident data and must not be presented as a production-accuracy claim.

### Delay prediction

The delay prediction is marked `DEMONSTRATION SAMPLE` whenever there is insufficient historical collection data. It is not a validated machine-learning model.

## MySQL Configuration

The local `.env.example` uses MySQL at `127.0.0.1:3306` with database `ecotrace`. Create that database before running migrations:

```sql
CREATE DATABASE ecotrace CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Set `DB_PASSWORD` in your local `.env` file (do not share or commit it), then run `php artisan migrate --seed`. The connection settings are:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecotrace
DB_USERNAME=root
DB_PASSWORD=
```

For production, use a dedicated database user with only the required privileges, and configure backups and restore procedures.

## Testing

```powershell
php artisan test --compact
npm run build
vendor/bin/pint --dirty --format agent
```

The test suite uses SQLite in-memory database configuration and does not require real external services.

## UI Validation Checklist

Before release, manually verify each role in both themes:

- `admin@ecotrace.local`
- `driver@ecotrace.local`
- `resident@ecotrace.local`

Test desktop, tablet, 390 px phone, and 320 px phone widths. Confirm:

- The theme toggle switches instantly and survives a refresh.
- The first visit follows system light/dark preference.
- The mobile sidebar opens, closes, and does not block the page.
- Tables remain readable without breaking the page.
- Forms have visible labels and keyboard focus.
- Success, validation, and destructive-action feedback is clear.
- Dark surfaces use readable borders and text.
- Reduced-motion and forced-colors preferences do not break controls.

## Production Limitations

Before deployment, complete and verify:

- Replace demonstration ML predictions with validated models and real data.
- Replace the public OSRM service with a controlled or self-hosted routing provider.
- Replace manual QR UUID entry with browser camera scanning.
- Add a real interactive Leaflet/OpenStreetMap truck view.
- Replace the Blade prototype with the requested React/TypeScript application if required.
- Add real GPS device integration and secure location access.
- Configure MySQL, HTTPS, backups, monitoring, and mail/SMS notifications.
- Rotate all development credentials and configure secure environment secrets.
- Run a browser end-to-end test suite and accessibility review.
