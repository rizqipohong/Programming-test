# Programming_Test

POS and inventory management SPA built with Laravel and Vue.

## Features
- Authentication (register, login, logout) with Sanctum
- Admin modules: employees, suppliers, categories, products
- Expenses and salaries
- Customers and POS cart
- Orders (today, all orders, order details)
- Dashboard and charts

## Tech stack
- Backend: Laravel 7, Sanctum, Intervention Image
- Frontend: Vue 2, Vue Router, Vuex, Bootstrap 4, Chart.js, SweetAlert2
- Build: Laravel Mix

## Setup
1. `composer install`
2. Copy `.env.example` to `.env`
3. `php artisan key:generate`
4. Configure `DB_*` in `.env`
5. `php artisan migrate`
6. `npm install`
7. `npm run dev`
8. `php artisan serve`

## Usage
- Open the site from `php artisan serve` (default http://localhost:8000).
- The admin SPA lives under `/admin` and requires login.
- API endpoints are under `/api` (see `routes/api.php`).

## Notes
- `routes/web.php` uses a catch-all route for Vue Router history mode.
