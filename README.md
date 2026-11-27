# Laravel 9 + Vue 2 Starter

A minimal starter project: a fresh Laravel 9 application with a Vue 2 front end, VeeValidate 2 and axios already wired up through Laravel Mix 5. It is a base to start new projects from, not an application. It has no models, routes or features beyond the framework defaults.

Built on the [Laravel](https://laravel.com) 9 application skeleton (MIT). The only changes from the stock skeleton are the front-end setup described below.

## What is set up

- `resources/js/app.js`:
  - registers Vue 2 globally, with jQuery, axios (also as `Vue.prototype.$http`) and VeeValidate 2
  - loads VeeValidate locale dictionaries for `ar`, `de`, `fa`, `fr`, `nl` and `tr`, and validates on `input|change|blur`
  - registers an `example-component` and mounts Vue on `#app`
- `resources/views/welcome.blade.php` renders `<example-component>` inside `#app` and loads the compiled `js/app.js`
- `package.json` uses Laravel Mix 5 scripts (`dev`, `watch`, `hot`, `prod`)

## Stack

PHP 8.0.2+, Laravel 9, Sanctum, Vue 2.7, VeeValidate 2, axios, jQuery, Laravel Mix 5, Sass.

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run dev
php artisan serve
```
