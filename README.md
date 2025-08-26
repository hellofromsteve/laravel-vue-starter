<p align="center">
  <a href="https://laravel.com" target="_blank">
    <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo">
  </a>
</p>

# Laravel Vue Starter (with Inertia.js)

A clean **Laravel + Inertia.js + Vue 3** starter template designed for developers who want the power of Laravel with Vue frontend — **without the stock Laravel Breeze/Jetstream components, icons, or authentication scaffolding**.

This repo gives you a barebones but production-ready starting point with essential tooling pre-configured.

---

## Features

- 🚀 **Laravel 11** backend with [Inertia.js](https://inertiajs.com/) + [Vue 3](https://vuejs.org/) frontend
- 🎨 [Tailwind CSS](https://tailwindcss.com) included for styling
- 🔗 [Tighten Co. Ziggy Routes](https://github.com/tighten/ziggy) pre-installed for route names in Vue
- 🌐 Global Vue components already registered in `app.js`:
    - `<Head>` (Inertia Head)
    - `<Link>` (Inertia Link)
- 🏷 Dynamic app title pulled from `.env` (`APP_TITLE`)
- 📐 Two built-in layouts:
    - `AppLayout` (default app layout)
    - `AuthLayout` (for authenticated areas — customize as you like)

---

## Getting Started

Clone the repo and run the following commands to get set up:

```bash
# Clone the repository
git clone https://github.com/hellofromsteve/laravel-vue-starter.git
cd laravel-vue-starter

# Copy environment file
cp .env.example .env

# Install backend and frontend dependencies
composer install
npm install

# Generate app key
php artisan key:generate

# Run development servers
php artisan serve
npm run dev
